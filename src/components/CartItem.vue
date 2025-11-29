<template>
  <div class="cart-item">
    <div class="left">
      <div class="name">{{ item.title }}</div>
      <div class="meta">By {{ item.chef }} • {{ item.level }}</div>
    </div>

    <div class="controls">
      <div class="qty">
        <button @click="$emit('decrement', item.id)" aria-label="decrement">−</button>
        <input type="number" :value="item.quantity" min="1" @input="onInput($event)" />
        <button @click="$emit('increment', item.id)" aria-label="increment">+</button>
      </div>

      <div class="line">{{ format(item.price * item.quantity) }}</div>

      <button class="remove" @click="$emit('remove', item.id)" aria-label="remove item">Remove</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CartItem',
  props: {
    item: { type: Object, required: true }
  },
  methods: {
    format(n) {
      try {
        return new Intl.NumberFormat(undefined, { style: 'currency', currency: this.item.currency || 'USD' }).format(n)
      } catch {
        return `${this.item.currency || '$'}${n}`
      }
    },
    onInput(e) {
      const val = parseInt(e.target.value, 10)
      if (!isNaN(val) && val > 0) {
        this.$emit('set-quantity', { id: this.item.id, quantity: val })
      }
    }
  }
}
</script>

<style scoped>
.cart-item{
  display:flex;
  justify-content:space-between;
  gap:12px;
  padding:10px 0;
  border-bottom:1px solid #eef2f7;
  align-items:center;
}
.left{
    flex:1
}
.name{
    font-weight:700
}
.meta{
    color:#6b7280;
    font-size:0.9rem;
    margin-top:4px
}
.controls{
    display:flex;
    align-items:center;
    gap:12px
}
.qty{
    display:flex;
    align-items:center;
    border:1px solid #e6eef6;
    border-radius:6px;
    overflow:hidden
}
.qty button{
    background:#f1f5f9;
    border:none;
    padding:6px 10px;
    cursor:pointer
}
.qty input{
    width:56px;
    text-align:center;
    border:0;
    padding:8px
}
.line{
    font-weight:700;
    min-width:90px;
    text-align:right
}
.remove{
    background:transparent;
    border:none;
    color:#ef4444;
    cursor:pointer
    }
</style>
