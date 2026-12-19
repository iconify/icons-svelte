<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gp2gf1b0f.css';
import '../../css/s/sqfgmvb1s.css';
import '../../css/z/zou8y-bpi.css';
import '../../css/q/ql0w9abps.css';
import '../../css/y/y1v4fab3k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gp2gf1b0f"/><path class="sqfgmvb1s"/><path class="zou8y-bpi"/><path class="ql0w9abps"/><path class="y1v4fab3k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:task-square-bulk" {...props}></Icon>
