<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/ap2ilbblh.css';
import '../../css/w/wqg4pfb1g.css';
import '../../css/a/ax34zlq4r.css';
import '../../css/b/biwl0zb5q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ap2ilbblh"/><path class="wqg4pfb1g"/><path class="ax34zlq4r"/><path class="biwl0zb5q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:discount-circle-bulk" {...props}></Icon>
