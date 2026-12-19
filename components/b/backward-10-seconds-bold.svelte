<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/jg7ueyr1x.css';
import '../../css/z/zqjpl1b7b.css';
import '../../css/x/xfb3r5usd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jg7ueyr1x"/><path class="zqjpl1b7b"/><path class="xfb3r5usd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:backward-10-seconds-bold" {...props}></Icon>
