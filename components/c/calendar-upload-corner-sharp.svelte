<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eluyvt8qa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:calendar-upload-corner-sharp" {...props}></Icon>
<style>
:global(.eluyvt8qa) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.535 21H4V5h16v6.127M4 9h16M8 3v2m8-2v2m5 13l-3-3l-3 3m3-3v6");
}

</style>
