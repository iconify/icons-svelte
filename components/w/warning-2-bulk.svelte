<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/zbiz9tbfq.css';
import '../../css/n/nphye9j3p.css';
import '../../css/x/xmcbcbbmh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="zbiz9tbfq"/><path class="nphye9j3p"/><path class="xmcbcbbmh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:warning-2-bulk" {...props}></Icon>
