<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lsbyrbcyh.css';
import '../../css/y/y8koknbkr.css';
import '../../css/i/is8r5ibtx.css';
import '../../css/n/ncis9bbkk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lsbyrbcyh"/><path class="y8koknbkr"/><path class="is8r5ibtx"/><path class="ncis9bbkk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:card-outline" {...props}></Icon>
