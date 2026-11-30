<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f__nic5ty.css';
import '../../css/f/fui3tvtyr.css';
import '../../css/l/ln2xwbcsy.css';
import '../../css/w/w6105m-jv.css';
import '../../css/s/slv365_-o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="f__nic5ty"/><path class="fui3tvtyr"/><path class="ln2xwbcsy"/><path class="w6105m-jv"/><path class="slv365_-o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:heading-4" {...props}></Icon>
