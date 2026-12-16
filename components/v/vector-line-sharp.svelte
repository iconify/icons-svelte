<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nduc1u_jy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:vector-line-sharp" {...props}></Icon>
<style>
:global(.nduc1u_jy) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 17L7 17L7 22L2 22L2 17ZM17 2L22 2L22 7L17 7L17 2ZM7 17L17 7");
}

</style>
