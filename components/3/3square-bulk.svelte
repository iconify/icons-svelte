<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/d675g0bxe.css';
import '../../css/x/xtnt6t0zh.css';
import '../../css/x/xkqulkbud.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="d675g0bxe"/><path class="xtnt6t0zh"/><path class="xkqulkbud"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:3square-bulk" {...props}></Icon>
