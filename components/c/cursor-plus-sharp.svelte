<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r7of_30ww"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:cursor-plus-sharp" {...props}></Icon>
<style>
:global(.r7of_30ww) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7.8628 21L2 3L20 9.1543L12.2258 12.919L7.8628 21ZM19 14L19 22M15 18L23 18");
}

</style>
