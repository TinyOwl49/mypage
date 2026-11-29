<script lang="ts">
    import { Canvas } from "@threlte/core";
    import type { Component } from "svelte";

    let {
        scene: Scene,
        height = "360px",
        ...restProps
    }: { scene: Component; height?: string } = $props();
</script>

<div class="three-embed" style:height {...restProps}>
    <Canvas>
        <Scene />
    </Canvas>
</div>

<style>
    .three-embed {
        width: 100%;
        max-width: 640px;
        margin: 1rem auto;
        border-radius: 8px;
        overflow: hidden;
    }
</style>
