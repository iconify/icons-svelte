<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/x4edmvb7u.css';
import '../../css/o/oonj60y0n.css';
import '../../css/u/uf493bcke.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="x4edmvb7u"/><path class="oonj60y0n"/><path class="uf493bcke"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:send-arrow-bulk" {...props}></Icon>
