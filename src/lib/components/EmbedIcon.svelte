<script lang="ts">
    import { asset } from "$app/paths";

    const { icon, style = "", ...restProps } = $props();
    let src: string | undefined = $state(undefined);
    let alt: string | undefined = $state(undefined);

    switch (icon) {
        case "kemono-friends":
            src = asset("imgs/embed-icon/kemonofriends.png");
            alt = "けものフレンズ";
    }
</script>

{#if src}
    <img
        {src}
        {alt}
        {...restProps}
        style="display: inline; height: 1.5lh; width: auto; vertical-align: top;{style}"
    />
{:else}
    <span>Not Found</span>
{/if}
