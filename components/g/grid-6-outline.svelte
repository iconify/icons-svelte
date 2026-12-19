<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ew6244cld.css';
import '../../css/d/drpt5br5z.css';
import '../../css/v/vqc76sb2w.css';
import '../../css/f/f4l_dll1q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ew6244cld"/><path class="drpt5br5z"/><path class="vqc76sb2w"/><path class="f4l_dll1q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:grid-6-outline" {...props}></Icon>
