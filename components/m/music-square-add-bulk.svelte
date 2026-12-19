<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/p6o7awb8p.css';
import '../../css/b/bid96bfzr.css';
import '../../css/a/acouy0-xs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="p6o7awb8p"/><path class="bid96bfzr"/><path class="acouy0-xs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:music-square-add-bulk" {...props}></Icon>
