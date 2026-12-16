<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="d69wcmv6j"/><circle class="pkngpb67c"/><path class="zialqvbnu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:sftpgo" {...props}></Icon>
<style>
:global(.d69wcmv6j) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M10.35 11.525c0-1.16.94-2.1 2.1-2.1h6.103a2.8 2.8 0 0 1 1.627.522l3.44 2.457a2.8 2.8 0 0 0 1.627.521H35.55c1.16 0 2.1.94 2.1 2.1v14a2.1 2.1 0 0 1-2.1 2.1h-23.1a2.1 2.1 0 0 1-2.1-2.1zM24 31.125v3.45");
}

:global(.pkngpb67c) {
  cx: 24px;
  cy: 36.575px;
  r: 2px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.zialqvbnu) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M26 36.575h6m-16 0h6");
}

</style>
