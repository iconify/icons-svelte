<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/wnq0-hbkm.css';
import '../../css/b/ba8o_xb_i.css';
import '../../css/q/qbi4tsbhr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="wnq0-hbkm"/><path class="ba8o_xb_i"/><path class="qbi4tsbhr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-3-bold" {...props}></Icon>
