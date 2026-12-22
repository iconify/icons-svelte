<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="beivvj7me"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:home-play-sharp" {...props}></Icon>
<style>
:global(.beivvj7me) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 3L21 9.95V21H3V9.95L12 3ZM9.498 9.28L15.874 13.5L9.498 17.72V9.28Z");
}

</style>
