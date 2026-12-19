<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hbxxt0xmq.css';
import '../../css/d/d4_b7e18q.css';
import '../../css/r/rqgptbcrh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hbxxt0xmq"/><path class="d4_b7e18q"/><path class="rqgptbcrh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ruler-pen-bold" {...props}></Icon>
