<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="zh4b4zs6k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:hashicorp-terraform" {...props}></Icon>
<style>
:global(.zh4b4zs6k) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m6.25 5.5l10.5 6v11l-10.5-6zm12.5 6.5l10.5 6v11l-10.5-6zm0 13.5l10.5 6v11l-10.5-6zm23-13.5l-10.5 6v11l10.5-6z");
}

</style>
