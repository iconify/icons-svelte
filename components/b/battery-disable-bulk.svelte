<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/q/q9_m3jb2i.css';
import '../../css/b/bgxd9fq5b.css';
import '../../css/x/xdivfztlo.css';
import '../../css/v/v8gx07lff.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="q9_m3jb2i"/><path class="bgxd9fq5b"/><path class="xdivfztlo"/><path class="v8gx07lff"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:battery-disable-bulk" {...props}></Icon>
