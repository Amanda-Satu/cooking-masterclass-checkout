<template>
  <aside class="cart-panel">
    <h2>Your cart</h2>

    <div v-if="cart.length === 0" class="empty">
      <p>Your cart is empty.</p>
      <small>Add classes from the catalogue to simulate checkout.</small>
    </div>

    <div v-else class="items">
      <CartItem
        v-for="it in cart"
        :key="it.id"
        :item="it"
        @increment="$emit('increment', $event)"
        @decrement="$emit('decrement', $event)"
        @remove="$emit('remove', $event)"
        @set-quantity="$emit('set-quantity', $event)"
      />
    </div>

    <div class="summary">
      <div class="row"><span>Subtotal</span><strong>{{ format(subtotal) }}</strong></div>
      <div class="row"><span>Tax ({{ (taxRate*100) | percent }})</span><strong>{{ format(tax) }}</strong></div>
      <div class="row total"><span>Grand total</span><strong>{{ format(total) }}</strong></div>

      <div class="actions">
        <button class="checkout" :disabled="cart.length === 0" @click="$emit('checkout')">Proceed (Prototype)</button>
        <button class="clear" @click="$emit('clear-cart')" :disabled="cart.length === 0">Clear cart</button>
      </div>
    </div>
  </aside>
</template>

<script>
import CartItem from './CartItem.vue'

export default {
  name: 'CartPanel',
  components: { CartItem },
  props: {
    cart: { type: Array, required: true },
    taxRate: { type: Number, default: 0.15 }
  },
  emits: ['increment', 'decrement', 'remove', 'set-quantity', 'checkout', 'clear-cart'],
  computed: {
    subtotal() {
      return this.cart.reduce((s, i) => s + (i.price * (i.quantity || 1)), 0)
    },
    tax() {
      return this.subtotal * this.taxRate
    },
    total() {
      return this.subtotal + this.tax
    }
  },
  methods: {
    format(n) {
      try {
        return new Intl.NumberFormat(undefined, { style: 'currency', currency: 'USD' }).format(n)
      } catch {
        return `$${n.toFixed(2)}`
      }
    }
  },
  filters: {
    percent(value) {
      return Math.round(value * 100) + '%'
    }
  }
}
</script>

<style scoped>
.cart-panel{
  background:#fff;
  padding:16px;
  border-radius:12px;
  box-shadow:0 10px 30px rgba(10,10,10,0.04);
  display:flex;
  flex-direction:column;
  gap:12px;
  min-width:300px;
}
.empty{
    color:#475569;
    background:#fbf8ff;
    padding:12px;
    border-radius:8px;
    text-align:center
}
.items{
    max-height:380px;
    overflow:auto;
    padding-right:6px
}
.summary{
    border-top:1px solid #eef2f7;
    padding-top:12px;
    display:flex;
    flex-direction:column;
    gap:8px
}
.row{
    display:flex;
    justify-content:space-between
}
.total{
    font-size:1.05rem
}
.actions{
    display:flex;
    gap:8px;
    justify-content:space-between;
    margin-top:8px
}
.checkout{
    background:#0ea5a4;
    color:white;
    border:none;
    padding:10px 14px;
    border-radius:8px;
    cursor:pointer;
    font-weight:700
}
.clear{
    background:transparent;
    border:1px solid #e6eef6;
    padding:8px 12px;
    border-radius:8px;
    cursor:pointer
}
.checkout[disabled], .clear[disabled]{
    opacity:0.5;cursor:not-allowed
    }
</style>
