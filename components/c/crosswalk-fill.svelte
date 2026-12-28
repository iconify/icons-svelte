<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rnwypcwtv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:crosswalk-fill" {...props}></Icon>
<style>
:global(.rnwypcwtv) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 22L6 2M22 22L18 2M7.2 20L7.9 13M12 20L12 13M16.8 20L16.1 13M12 2L12 7");
}

</style>
