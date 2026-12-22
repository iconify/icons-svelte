<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="k8k5xbcwl"/><path class="wqvqcp3qm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:bank-duocolor-round" {...props}></Icon>
<style>
:global(.k8k5xbcwl) {
  stroke-opacity: 0.4;
  d: path("M6 11v6m4-6v6m4-6v6m4-6v6");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.wqvqcp3qm) {
  d: path("M12 7H5c-.458 0-.591-.626-.172-.812l5.547-2.466a4 4 0 0 1 3.25 0l5.547 2.466c.42.186.286.812-.172.812zM3 21h18");
}

</style>
