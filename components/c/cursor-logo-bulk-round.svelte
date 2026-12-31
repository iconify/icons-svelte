<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jj9c9-9gt"/><path class="dc9061bwv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:cursor-logo-bulk-round" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.dc9061bwv) {
  d: path("M20.294 6.634c.309.179.5.509.5.866v9c0 .357-.191.687-.5.866l-7.794 4.5a1 1 0 0 1-1 0l-7.794-4.5a1 1 0 0 1-.5-.866v-9c0-.357.191-.687.5-.866l7.794-4.5a1 1 0 0 1 1 0ZM12 4.155L5.206 8.077v7.846L12 19.845l6.794-3.922V8.077Z");
}

:global(.jj9c9-9gt) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M20.294 6.634c.309.179.5.509.5.866v9c0 .357-.191.687-.5.866l-7.794 4.5a1 1 0 0 1-1 0l-7.794-4.5a1 1 0 0 1-.5-.866v-9c0-.357.191-.687.5-.866l7.794-4.5a1 1 0 0 1 1 0ZM5.206 8.077L12 12v7.845l6.794-11.768Z");
}

</style>
