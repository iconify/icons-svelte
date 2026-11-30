<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e4gc06bjz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:files-sharp" {...props}></Icon>
<style>
:global(.e4gc06bjz) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M16 4L16 2L3 2L3 17L5 17M15 7L8 7L8 22L21 22L21 13ZM15 7L15 13L21 13");
}

</style>
