<template>
  <section class="catalogue">
    <h2>Courses</h2>
    <p class="sub">Browse classes and add them to your cart.</p>

    <div class="grid">
      <CourseCard
        v-for="c in courses"
        :key="c.id"
        :course="c"
        @add-to-cart="$emit('add-to-cart', $event)"
      />
    </div>
  </section>
</template>

<script>
import CourseCard from './CourseCard.vue'

export default {
  name: 'CourseList',
  components: { CourseCard },
  props: {
    courses: { type: Array, required: true }
  }
}
</script>

<style scoped>
.catalogue{
    margin-bottom:16px
}
.sub{
    color:#6b7280;
    margin:4px 0 12px
}
.grid{
  display:grid;
  gap:12px;
  grid-template-columns: repeat(2, 1fr);
}
@media (max-width:900px){
  .grid{grid-template-columns: 1fr}
}
</style>
