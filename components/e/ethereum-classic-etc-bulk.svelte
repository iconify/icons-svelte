<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/r6m5o3lql.css';
import '../../css/o/ony9j0qwr.css';
import '../../css/d/d1n9thrpc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="r6m5o3lql"/><path class="ony9j0qwr"/><path class="d1n9thrpc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ethereum-classic-etc-bulk" {...props}></Icon>
