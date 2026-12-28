<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qubjr2b_g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:layer-grid-sharp" {...props}></Icon>
<style>
:global(.qubjr2b_g) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 4L22 9.5014L22 14.4986L12 20L2 14.4986L2 9.5014ZM2 9.5014L12 15.1514L22 9.5014M12 15.1514L12 20M17 6.7507L7 12.3264M7 6.7507L17 12.3264");
}

</style>
