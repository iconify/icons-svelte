<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/z15eqwb2b.css';
import '../../css/m/m5b1pvzzl.css';
import '../../css/j/jbxlrgbvx.css';
import '../../css/g/gesvnwbjk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="z15eqwb2b"/><path class="m5b1pvzzl"/><path class="jbxlrgbvx"/><path class="gesvnwbjk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:element-plus-bold" {...props}></Icon>
