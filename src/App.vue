<template>
  <main class="app">
    <h1>Welcome to Vue Demo Lecture</h1>
    <p>This is a simple Vue.js application to demonstrate basic concepts.</p>

    <section>
      <h2>App 1: Course Cards</h2>
      <CourseCardsApp />
    </section>

    <hr>

    <section>
      <h2>App 2: Feedback Board</h2>
      <FeedbackBoardApp />
    </section>
  </main>
</template>

<script>
import CourseCardsApp from './components/CourseCardsApp.vue';
import FeedbackBoardApp from './components/FeedbackBoardApp.vue';

  // Import components when ready
  // export default is used to define the component
  export default {
    name: 'App',
    components: {
      CourseCardsApp,
      FeedbackBoardApp
    }
  }
</script>

<style scoped>
  .app {
    max-width: 800px;
    margin: 0 auto;
    padding: 2rem;
    /* Let's use a clean modern font */
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  }

  section {
    margin-top: 2rem;
  }
</style>