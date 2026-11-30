<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vzdt2julk.css';
import '../../css/y/yia6l4bes.css';
import '../../css/t/t6uxlzwuw.css';
import '../../css/v/vwzk8pbpk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vzdt2julk"/><path class="yia6l4bes"/><path class="t6uxlzwuw"/><path class="vwzk8pbpk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:corner-left-up-duotone" {...props}></Icon>
