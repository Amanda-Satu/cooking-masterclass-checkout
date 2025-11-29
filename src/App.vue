<template>
  <div class="app">
    <header class="top">
      <div>
        <h1>Cooking Masterclass</h1>
    
      </div>

      <div class="cart-badge">
        <button class="badge" @click="toggleCartVisibility">
          🛒 Cart ({{ cartItemCount }})
        </button>
      </div>
    </header>

    <main class="content">
      <section class="left">
        <CourseList :courses="courses" @add-to-cart="handleAddToCart" />
      </section>

      <section class="right">
        <!-- show cart panel always on wide screens; toggled on narrow screens -->
        <CartPanel
          v-if="cartVisible"
          :cart="cart"
          :taxRate="taxRate"
          @increment="incrementQuantity"
          @decrement="decrementQuantity"
          @remove="removeFromCart"
          @set-quantity="setQuantity"
          @checkout="onCheckout"
          @clear-cart="clearCart"
        />
      </section>
    </main>

    <!-- small-screen floating cart button opens cart modal (simple) -->
    <div v-if="showModal" class="modal" @click.self="closeModal">
      <div class="modal-inner">
        <CartPanel
          :cart="cart"
          :taxRate="taxRate"
          @increment="incrementQuantity"
          @decrement="decrementQuantity"
          @remove="removeFromCart"
          @set-quantity="setQuantity"
          @checkout="onCheckout"
          @clear-cart="clearCart"
        />
        <button class="close-modal" @click="closeModal">Close</button>
      </div>
    </div>
  </div>
</template>

<script>
import CourseList from './components/CourseList.vue'
import CartPanel from './components/CartPanel.vue'
import coursesData from './data/courses'

const STORAGE_KEY = 'cm_cart_v1'

export default {
  name: 'App',
  components: { CourseList, CartPanel },
  data() {
    return {
      courses: coursesData,
      cart: [],
      taxRate: 0.15,
      cartVisible: true,
      showModal: false
    }
  },
  created() {
    // hydrate cart from localStorage
    try {
      const raw = localStorage.getItem(STORAGE_KEY)
      if (raw) this.cart = JSON.parse(raw)
    } catch (e) {
      console.warn('Failed to read cart from storage', e)
    }

    // responsive default: hide side cart on small screens
    this.cartVisible = window.innerWidth >= 900
    window.addEventListener('resize', this.onResize)
  },
  beforeUnmount() {
    window.removeEventListener('resize', this.onResize)
  },
  watch: {
    cart: {
      deep: true,
      handler() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(this.cart))
        } catch (e) {
          console.warn('Failed to save cart', e)
        }
      }
    }
  },
  computed: {
    cartItemCount() {
      return this.cart.reduce((s, i) => s + (i.quantity || 0), 0)
    }
  },
  methods: {
    onResize() {
      this.cartVisible = window.innerWidth >= 900
    },
    toggleCartVisibility() {
      if (window.innerWidth >= 900) {
        this.cartVisible = !this.cartVisible
      } else {
        // open modal on small screens
        this.showModal = true
      }
    },
    closeModal() {
      this.showModal = false
    },

    // add course to cart (increases qty if already present)
    handleAddToCart(course) {
      if (!course.available) return

      const existing = this.cart.find(i => i.id === course.id)
      if (existing) {
        existing.quantity = (existing.quantity || 0) + 1
      } else {
        this.cart.push({ ...course, quantity: 1 })
      }
    },

    incrementQuantity(id) {
      const it = this.cart.find(i => i.id === id)
      if (it) it.quantity = (it.quantity || 0) + 1
    },

    decrementQuantity(id) {
      const it = this.cart.find(i => i.id === id)
      if (it && it.quantity > 1) it.quantity -= 1
    },

    setQuantity({ id, quantity }) {
      const it = this.cart.find(i => i.id === id)
      if (it) it.quantity = Math.max(1, quantity)
    },

    removeFromCart(id) {
      this.cart = this.cart.filter(i => i.id !== id)
    },

    clearCart() {
      if (!confirm('Clear the cart?')) return
      this.cart = []
    },

    onCheckout() {
      // simple prototype behaviour: show summary and clear cart
      alert(`Checkout prototype:\nItems: ${this.cartItemCount}\nSubtotal: ${this.cart.reduce((s,i)=>s+i.price*i.quantity,0).toFixed(2)}`)
    }
  }
}
</script>

<style scoped>
/* Global app layout */
.app{max-width:1100px;margin:18px auto;padding:0 16px;font-family:Inter,system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial}
.top{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px}
.top h1{margin:0}
.tag{margin:4px 0 0;color:#6b7280}
.cart-badge .badge{background:#0f172a;color:#fff;padding:8px 12px;border-radius:8px;border:none;cursor:pointer}

/* content layout */
.content{display:grid;grid-template-columns:1fr 360px;gap:18px}
/*.left{}
.right{}
*/

/* modal for small screens */
.modal{position:fixed;inset:0;background:rgba(0,0,0,0.45);display:flex;align-items:center;justify-content:center;padding:20px;z-index:60}
.modal-inner{max-width:480px;width:100%;position:relative}
.close-modal{margin-top:8px;background:#fff;border:1px solid #e6eef6;padding:8px 12px;border-radius:8px;cursor:pointer}

/* responsive */
@media (max-width:900px){
  .content{grid-template-columns:1fr}
  .cart-badge .badge{position:fixed;right:16px;bottom:16px;z-index:50}
}
</style>
