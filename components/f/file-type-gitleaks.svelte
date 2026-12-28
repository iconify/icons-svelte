<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":32,"height":32};
const content = `<g transform="translate(-.86 .31)scale(.15271)" class="s_q5soipw"><path class="pzn8y-rhp"/><g class="gnoxdsb7o"><circle class="ug14i4bzq"/><circle class="xs22y2bce"/><circle class="h6hs2xbsk"/></g><path id="SVGvO2aedgT" class="qlf9p-bmj"/><use x="-41.7" y="38.8" href="#SVGvO2aedgT"/></g><path class="da8sgjpiv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vscode-icons:file-type-gitleaks" {...props}></Icon>
<style>
:global(.da8sgjpiv) {
  fill: var(--svg-color--d2d2d2, #d2d2d2);
  d: path("M14.17 5.87h.53l3.13 6.46h-.53z");
}

:global(.gnoxdsb7o) {
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

:global(.h6hs2xbsk) {
  cx: 89.6px;
  cy: 137.7px;
  r: 8.8px;
}

:global(.pzn8y-rhp) {
  d: path("M80.5 20.4H47.9v155.3h31.4M98.5 20.4h74.4v155.3h-72.8M89.6 36.5v80.9");
}

:global(.qlf9p-bmj) {
  stroke-dasharray: 4.4 7.4;
  d: path("M122.5 120.7v29m5.1-23.1v29m5-34.9v29m5.1-23.1v29");
}

:global(.s_q5soipw) {
  fill: none;
  stroke: var(--svg-color--d2d2d2, #d2d2d2);
  stroke-width: var(--svg-stroke-width--3px, 3px);
}

:global(.ug14i4bzq) {
  cx: 89.6px;
  cy: 21.1px;
  r: 8.8px;
}

:global(.xs22y2bce) {
  cx: 131.3px;
  cy: 98.9px;
  r: 8.8px;
}

</style>
