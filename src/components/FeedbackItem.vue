<!-- HTML -->
<template>
    <!-- BaseCard is a wrapper component with named slots.
         We use the header and footer slots below to inject specific content.
         Named slots keep this component flexible (header/footer can be different for each use). -->
    <BaseCard>
        <template #header>
            <h4>Feedback #{{ feedback.id }}</h4>
        </template>

        <!-- Show the message and rating from the passed-in feedback prop -->
        <p>{{ feedback.message }}</p>
        <p><strong>Rating:</strong> {{ feedback.rating }}/5</p>

        <template #footer>
            <!-- Clicking Archive emits an event so the parent can handle deletion/archiving -->
            <button type="button" @click="archive">Archive</button>
        </template>
    </BaseCard>
</template>

<!-- JavaScript -->
<script>
    import BaseCard from './BaseCard.vue';

    export default {
        name: 'FeedbackItem',
        components: {
            BaseCard
        },
        props: {
            /* props are how parent components pass data down.
               feedback is expected to be an object and is required. */
            feedback: {
                type: Object,
                required: true
            }
        },
        /* Declare emitted events so tools and devs know what this component will send upward.
           'archive' is emitted when the user clicks the Archive button. */
        emits: ['archive'],
        methods: {
            /* Emit the 'archive' event with the feedback id so the parent can identify which item
               to remove or archive. We pass the id (a small, stable value) instead of the whole
               object to keep the event payload minimal and clear. */
            archive(){
                this.$emit('archive', this.feedback.id);
            }
        }
    }
</script>

<!-- CSS -->
<style scoped>
    /* Scoped styles apply only to this component */
    button {
        background-color: #e74c3c;
        color: white;
        border: none;
        padding: 0.5rem 1rem;
        border-radius: 4px;
        cursor: pointer;
    }

    button:hover {
        background-color: #c0392b;
    }   
</style>