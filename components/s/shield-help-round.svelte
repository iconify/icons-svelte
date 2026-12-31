<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="exv4s-d-o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:shield-help-round" {...props}></Icon>
<style>
:global(.exv4s-d-o) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 3q3.5 3 7 3a1 1 0 0 1 1 1v3c0 5.5-3.5 9-8 11c-4.5-2-8-5.5-8-11V7a1 1 0 0 1 1-1q3.5 0 7-3m-2 8a2 2 0 1 1 2 2m0 3h.01");
}

</style>
