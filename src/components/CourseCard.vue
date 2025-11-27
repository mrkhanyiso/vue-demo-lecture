<!-- HTML -->
<template>
    <!--
        CourseCard is a single-item component that shows one course.
        When you render many CourseCard components in a parent, you'll use v-for.
        Always add a unique :key on the element created by v-for (best is a numeric id).
        Example in parent:
          <CourseCard
            v-for="course in courses"
            :key="course.id"        <-- :key helps Vue track items efficiently
            :course="course"
          />
        Avoid using non-unique values (like same title for multiple items) as keys.
    -->
    <article class="course-card">
        <h3>{{ course.title }}</h3>
        <p>{{ course.description }}</p>
        <p><strong>Duration:</strong> {{ course.duration }}</p>
        <p><strong>Level:</strong> {{ course.level }}</p>

        <!--
            We show the course.title in the alert because it's the human-friendly name
            that tells the user which course they enrolled in. In code you might use
            course.id for data operations and course.title only for display.
        -->
        <button @click="handleEnroll">Enroll Now</button>
    </article>
</template>

<!-- JAVASCRIPT -->
<script>
    export default {
        name: 'CourseCard',
        // Props are how we receive data from a parent component.
        // We expect a single `course` object with the properties used above.
        props: {
            course: {
                type: Object,
                required: true // Helpful for beginners: Vue will warn if parent doesn't pass this prop
            }
        },
        methods: {
            // This method runs when the user clicks the button.
            // In a real app you would likely emit an event to the parent or call an API.
            handleEnroll() {
                // Simple UX feedback for demo purposes
                alert(`Enrolled in ${this.course.title}!`);
            }
        }
    }
</script>

<style scoped>
    /* scoped means these styles only apply to this component instance,
       preventing accidental global style collisions. */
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