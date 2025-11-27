<template>
    <div class="feedback-board-app">
        <h3>Feedback Board App Component</h3>
        <p>This feedback board shows how to reuse components, use slots, and manage state in a parent</p>

        <BaseCard>
            <template #header>
                <h4>Submit Your Feedback</h4>
            </template>

            <form @submit.prevent="handleSubmit">
                <div>
                    <label for="message"><b>Message</b></label>
                    <br />
                    <label>What did you think of today's session?</label> <br/>
                    <input id="message" v-model="form.message" type="text" placeholder="Enter your feedback" />
                </div>

                <div style="margin-top: 0.5rem;">
                    <label for="rating">Rating (1 to 5)</label> <br/>
                    <input id="rating" v-model.number="form.rating" type="number" min="1" max="5" />
                </div>

                <button type="submit" style="margin-top: 0.5rem;">Submit</button>
            </form>
        </BaseCard>

        <div v-if="feedbackList.length > 0">
            <h3>Submitted Feedback</h3>
            <FeedbackItem
                v-for="item in feedbackList"
                :key="item.id"
                :feedback="item"
                @archive="handleArchive"
            />
        </div>
        <div v-else>
            <p>No feedback submitted yet.</p>   
        </div>
    </div>
</template>

<script>
import BaseCard from './BaseCard.vue';
import FeedbackItem from './FeedbackItem.vue';

    export default {
        name: 'FeedbackBoardApp',
        components: {
            BaseCard,
            FeedbackItem
        },
        data() {
            return {
                nextID: 1,
                form: {
                    message: '',
                    rating: 5
                },
                feedbackList: [],
            }
        },
        methods: {
            handleSubmit() {
                if(!this.form.message.trim()) {
                    alert('Please enter a feedback message.');
                    return;
                }

                this.feedbackList.push({
                    id: this.nextID++,
                    message: this.form.message,
                    rating: this.form.rating
                });

                this.form.message = '';
                this.form.rating = 5;
            },
            handleArchive(feedbackID) {
                this.feedbackList = this.feedbackList.filter(item => item.id !== feedbackID);
            }
        }
    }
</script>

<style scoped>
    .feedback-board-app {
        border: 1px solid #ccc;
        padding: 1rem;
        border-radius: 8px;
        background-color: #f0f8ff;
    }

    form div {
        margin-bottom: 0.5rem;
    }   

    input[type="text"], input[type="number"] {
        width: 100%;
        padding: 0.5rem;
        box-sizing: border-box;
        border: 1px solid #ccc;
        border-radius: 4px;
    }

    button {
        padding: 0.5rem 1rem;
        background-color: #28a745;
        color: white;
        border: none;
        border-radius: 4px;
        cursor: pointer;
    }

    button:hover {
        background-color: #218838;
    }
</style>