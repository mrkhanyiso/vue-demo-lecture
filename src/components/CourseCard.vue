<!-- HTML -->
<template>
    <article class="course-card">
        <h3>{{ course.title }}</h3>
        <p>{{ course.description }}</p>
        <p><strong>Duration:</strong> {{ course.duration }}</p>
        <p><strong>Level:</strong> {{ course.level }}</p>
        <button @click="handleEnroll">Enroll Now</button>
    </article>
</template>

<!-- JAVASCRIPT -->
<script>
    export default {
        name: 'CourseCard',
        // Props are how we pass data into components
        props: {
            course: {
                type: Object,
                required: true
            }
        },
        methods: {
            handleEnroll() {
                alert(`Enrolled in ${this.course.title}!`);
            }
        }
    }
</script>

<style scoped>
    .course-card {
        border: 1px solid #ccc;
        padding: 1rem;
        border-radius: 8px;
        background-color: #f9f9f9;
        margin-bottom: 1rem;
    }

    .course-card h3 {
        margin-top: 0;
    }

    .course-card button {
        margin-top: 1rem;
        padding: 0.5rem 1rem;
        background-color: #007bff;
        color: white;
        border: none;
        border-radius: 4px;
        cursor: pointer;
    }

    .course-card button:hover {
        background-color: #0056b3;
    }
</style>