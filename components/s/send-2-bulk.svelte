<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hq1d47jdo.css';
import '../../css/i/i6xyasbfm.css';
import '../../css/y/y46gribru.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hq1d47jdo"/><path class="i6xyasbfm"/><path class="y46gribru"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:send-2-bulk" {...props}></Icon>
