<script lang="ts">
    import type { Snippet } from "svelte";
    import type { HTMLAttributes } from "svelte/elements";
    import { slide } from "svelte/transition";

    type Props = Omit<HTMLAttributes<HTMLDivElement>, "title"> & {
        /** クリックする見出し部分 (文字列 or Snippet) */
        title: string | Snippet;
        /** 最初から開いておくか */
        open?: boolean;
        children: Snippet;
    };

    let { title, open = $bindable(false), children, ...rest }: Props = $props();

    const contentId = $props.id();

    const onclick = () => {
        open = !open;
    };
</script>

<div {...rest}>
    <button
        type="button"
        class="accordion-header"
        aria-expanded={open}
        aria-controls={contentId}
        {onclick}
    >
        <span class="accordion-icon" class:open aria-hidden="true">▶</span>
        {#if typeof title === "string"}
            {title}
        {:else}
            {@render title()}
        {/if}
    </button>
    {#if open}
        <div id={contentId} class="accordion-content" transition:slide={{ duration: 200 }}>
            {@render children()}
        </div>
    {/if}
</div>

<style>
    .accordion-header {
        display: flex;
        align-items: center;
        gap: 0.4em;
        width: 100%;
        padding: 0;
        border: none;
        background: none;
        color: inherit;
        font: inherit;
        text-align: left;
        cursor: pointer;
    }

    .accordion-icon {
        display: inline-block;
        font-size: 0.7em;
        transition: transform 0.2s;
    }

    .accordion-icon.open {
        transform: rotate(90deg);
    }

    .accordion-content {
        padding-top: 0.3em;
    }
</style>
