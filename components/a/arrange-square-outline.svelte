<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ew6244cld.css';
import '../../css/d/ddh2tylrh.css';
import '../../css/f/f53g510nh.css';
import '../../css/i/ipym-rfrv.css';
import '../../css/c/c6cwlpb-p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ew6244cld"/><path class="ddh2tylrh"/><path class="f53g510nh"/><path class="ipym-rfrv"/><path class="c6cwlpb-p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrange-square-outline" {...props}></Icon>
