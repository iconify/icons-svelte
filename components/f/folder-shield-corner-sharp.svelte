<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="br9yc4bnz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:folder-shield-corner-sharp" {...props}></Icon>
<style>
:global(.br9yc4bnz) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.242 20H3V4h7l2 2h9v5.451M18 15q1.5 1 3 1v1c0 2-1.25 3.25-3 4c-1.75-.75-3-2-3-4v-1q1.5 0 3-1");
}

</style>
