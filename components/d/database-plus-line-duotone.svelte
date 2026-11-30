<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xycyexzzb"/><path class="pnsqrfbsg"/><path class="tgq61ebpw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="solar:database-plus-line-duotone" {...props}></Icon>
<style>
:global(.hntgybcog) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

:global(.pnsqrfbsg) {
  d: path("M15.7998 19.8999H19.9998");
}

:global(.tgq61ebpw) {
  d: path("M17.8999 17.8V22");
}

:global(.xycyexzzb) {
  d: path("M4 6V18C4 20.2091 7.5817 22 12 22C12.4772 22 12.9447 21.9791 13.399 21.939M4 6C4 8.2091 7.5817 10 12 10C16.4183 10 20 8.2091 20 6M4 6C4 3.7909 7.5817 2 12 2C16.4183 2 20 3.7909 20 6M20 6V15.4521M19.9999 12C19.9999 13.0171 19.2407 13.9455 17.9902 14.6513M15.6974 15.5481C14.5916 15.8368 13.3339 16 12 16C7.5817 16 4 14.2091 4 12");
  opacity: var(--svg-opacity--0-5, 0.5);
}

</style>
