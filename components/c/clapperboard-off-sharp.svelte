<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="flr3r_bps"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:clapperboard-off-sharp" {...props}></Icon>
<style>
:global(.flr3r_bps) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7.6569 3L8.6569 3L21 3L21 15.3431L21 16.3431M21 21L3 21L3 3M12.6569 8L13.6569 8L21 8M15.5 8L17.5 3M1.7071 1.7071L22.2929 22.2929");
}

</style>
