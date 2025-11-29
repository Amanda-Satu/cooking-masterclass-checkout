<template>
  <article class="course-card">
    <div class="thumb" v-if="course.thumbnail">
      <img :src="course.thumbnail" :alt="course.title" />
    </div>

    <div class="card-body">
      <h3 class="title">{{ course.title }}</h3>
      <p class="chef">By {{ course.chef }} • <span class="level">{{ course.level }}</span></p>

      <div class="bottom">
        <div class="price">{{ formattedPrice }}</div>

        <div class="actions">
          <button
            class="add"
            :disabled="!course.available"
            @click="$emit('add-to-cart', course)"
            aria-pressed="false"
          >
            {{ course.available ? 'Add to cart' : 'Sold out' }}
          </button>
        </div>
      </div>
    </div>
  </article>
</template>

<script>
export default {
  name: 'CourseCard',
  props: {
    course: { type: Object, required: true }
  },
  computed: {
    formattedPrice() {
      try {
        return new Intl.NumberFormat(undefined, {
          style: 'currency',
          currency: this.course.currency || 'USD'
        }).format(this.course.price)
      } catch {
        return `${this.course.currency || '$'}${this.course.price}`
      }
    }
  }
}
</script>

<style scoped>
.course-card{
  background:#fff;
  border-radius:10px;
  padding:12px;
  box-shadow:0 6px 18px rgba(10,10,10,0.04);
  display:flex;
  flex-direction:column;
  gap:10px;
}
.thumb img{
width:100%; 
height:140px; 
object-fit:cover; 
border-radius:8px
}
.title{
margin:0;
font-size:1.05rem
}
.chef{
margin:4px 0 0;
color:#6b7280
}
.level{
  background:#f3f4f6;
  padding:3px 8px;
  border-radius:999px;
  font-weight:600;
  margin-left:6px
}
.bottom{
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-top:8px
}
.price{
  font-weight:800
}
.add{
  background:#0ea5a4;
  color:#fff;
  border:none;
  padding:8px 10px;
  border-radius:8px;
  cursor:pointer;
  font-weight:700
}
.add[disabled]{
  opacity:0.5;
  cursor:not-allowed;
  background:#94a3b8
  }
</style>
