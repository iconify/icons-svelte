<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/ju6nm9bdi.css';
import '../../css/p/p2yl56b4o.css';
import '../../css/q/qp2t27b0q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ju6nm9bdi"/><path class="p2yl56b4o"/><path class="qp2t27b0q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-octagon-outline" {...props}></Icon>
