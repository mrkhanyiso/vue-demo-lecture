<!-- HTML -->
<template>
    <!--
        BaseCard is a small, reusable wrapper component that provides
        a consistent structure (header, body, footer) and styling for content.

        Notes:
        - Named slots (like "header" and "footer") let a parent component
          inject specific pieces of content into those areas.
        - The default (unnamed) slot is used for the main card body.
        - We check $slots.header / $slots.footer so we only render those
          sections when the parent actually provides them.
        - When rendering lists in templates, use v-for with a unique :key
          so Vue can track items efficiently. Example:
            <li v-for="item in items" :key="item.id">{{ item.text }}</li>
    -->

    <!-- Only render the header section if a parent provided content for the named "header" slot -->
    <div class="base-card">
        <header v-if="$slots.header" class="base-card__header">
            <!-- Named slot "header": parent can pass specific header content here -->
            <slot name="header" />
        </header>

        <section class="base-card__body">
            <!-- Default slot: main content goes here (no name required) -->
            <slot />
        </section>

        <!-- Only render the footer section if a parent provided content for the named "footer" slot -->
        <footer v-if="$slots.footer" class="base-card__footer">
            <!-- Named slot "footer": parent can pass specific footer content here -->
            <slot name="footer" />
        </footer>
    </div>
</template>

<!-- JavaScript -->
<script>
    export default {
        name: 'BaseCard',
        // The "name" option makes debugging easier and helps some tooling/registration patterns.
        // No props or data are needed for this simple presentational component.
    }
</script>

<!-- CSS -->
<style scoped>
    /* These styles are scoped to this component only (won't affect other components) */
    .base-card {
        border: 1px solid #ddd;
        border-radius: 8px;
        box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
        padding: 1rem;
        background-color: #fff;
        margin-bottom: 1rem;
    }

    .base-card__header,
    .base-card__footer {
        padding: 0.5rem 0;
        border-bottom: 1px solid #eee;
    }

    .base-card__footer {
        border-top: 1px solid #eee;
        border-bottom: none;
    }

    .base-card__body {
        padding: 1rem 0;
    }
</style>