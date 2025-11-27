<!-- HTML SECTION -->
<template>
    <div class="course-card-app">
        <p>We will display a list of courses using <b>Vue.Js</b></p>
        <hr>
        
        <div class="course-list">
            <!-- V-FOR: Loop through the courses array and create one card for each course -->
            <!-- :KEY: Give each course a unique ID so Vue knows which card is which -->
            <CourseCard 
                v-for="course in courses" 
                :key="course.id" 
                :course="course"
                @enroll="handleError"
            />
        </div>
    </div>
</template>

<!-- JAVASCRIPT SECTION -->
<script>
import { handleError } from 'vue';
import CourseCard from './CourseCard.vue';

    export default {
        name: 'CourseCardsApp',
        components: {
            CourseCard
        },
        
        // data() returns the information our component uses. Vue updates the page when this changes
        data() {
            return {
                // courses is an array (list) of course objects
                courses: [
                    {
                        id: 1,
                        title: 'HTML & CSS Basics',
                        description: 'Learn the fundamentals of web development with HTML and CSS.',
                        duration: '4 weeks',
                        level: 'Beginner'
                    },
                    {
                        id: 2, 
                        title: 'JavaScript Essentials', 
                        description: 'Master the core concepts of JavaScript programming.',
                        duration: '6 weeks',
                        level: 'Intermediate'
                    },
                    {
                        id: 3, 
                        title: 'Vue.js for Beginners',
                        description: 'Get started with Vue.js and build dynamic web applications.',
                        duration: '5 weeks',
                        level: 'Beginner'
                    }
                ]
            }
        },
        methods: {
            handleError(course){
                this.selectedCourse = course;
                alert(`Enrolled in ${course.title}!`);
            }
        }
    }
</script>

<style scoped>
    .course-list {
        display: flex;
        flex-direction: column;
        gap: 1rem;
    }
</style>
