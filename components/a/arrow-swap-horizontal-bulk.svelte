<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/u9c7lsb8x.css';
import '../../css/c/cdlud1bch.css';
import '../../css/c/cl7k6p2hq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="u9c7lsb8x"/><path class="cdlud1bch"/><path class="cl7k6p2hq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-swap-horizontal-bulk" {...props}></Icon>
