<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pi6gflb4n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:line-dot-left-horizontal" {...props}></Icon>
<style>
:global(.pi6gflb4n) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 12C2 9.2386 4.2386 7 7 7C9.7614 7 12 9.2386 12 12C12 14.7614 9.7614 17 7 17C4.2386 17 2 14.7614 2 12ZM12 12L22 12");
}

</style>
