<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/htlt03btm.css';
import '../../css/g/gwonplbpb.css';
import '../../css/c/cq7evxbqd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="htlt03btm"/><path class="gwonplbpb"/><path class="cq7evxbqd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:volume-low-2-bulk" {...props}></Icon>
