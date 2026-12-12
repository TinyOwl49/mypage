<script lang="ts">
    let { children } = $props();
</script>

<main class="artnote">
    {@render children()}
</main>

<style lang="scss">
    main {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 16px;
        font-family: "Zen Kaku Gothic New", sans-serif;
        font-weight: 400;
        font-style: normal;
        font-size: 1.3rem;
    }

    :global(html:has(.artnote) main canvas) {
        display: block;
        margin-inline: auto;
    }

    :global(html:has(.artnote)) {
        --primary-color: #eee;
        background-color: black;
    }
</style>
