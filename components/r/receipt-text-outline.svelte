<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/v/vl8d0cbzj.css';
import '../../css/f/f711r7bcv.css';
import '../../css/j/j7pj69x0x.css';
import '../../css/z/zrsb8s31p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vl8d0cbzj"/><path class="f711r7bcv"/><path class="j7pj69x0x"/><path class="zrsb8s31p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:receipt-text-outline" {...props}></Icon>
