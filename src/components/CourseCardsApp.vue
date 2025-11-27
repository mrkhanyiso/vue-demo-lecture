<!-- HTML SECTION -->
<template>
    <div class="course-card-app">
        <p>We will display a list of courses using <b>Vue.Js</b></p>
        <hr>
        
        <div class="course-list">
            <!-- V-FOR: Loop through the courses array and create one card for each course -->
            <!-- :KEY: Give each course a unique ID so Vue knows which card is which -->
            <article 
                v-for="course in courses"
                :key="course.id"
                class="course-card">
                
                <!-- {{ }} Show data from the component. course.title gets the title from each course -->
                <h4>{{ course.title }}</h4>
                <p>{{ course.description }}</p>
                <p><strong>Duration:</strong> {{ course.duration }}</p>
                <p><strong>Level:</strong> {{ course.level }}</p>
            </article>
        </div>
    </div>
</template>

<!-- JAVASCRIPT SECTION -->
<script>
    export default {
        name: 'CourseCardsApp',
        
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
        }
    }
</script>

<style scoped>
    .course-card-app {
        border: 1px solid #ccc;
        padding: 1rem;
        border-radius: 8px;
        background-color: #e6f7ff;
    }

    .course-list {
        display: flex;
        flex-direction: column;
        gap: 1rem;
    }

    .course-card {
        border: 1px solid #aaa;
        padding: 1rem;
        border-radius: 6px;
        background-color: #ffffff;
    }   

    .course-card h4 {
        margin: 0 0 0.5rem 0;
    }

    .course-card p {
        margin: 0.25rem 0;
    }
</style>
