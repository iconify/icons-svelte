<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/e/ey-iqibqg.css';
import '../../css/f/fivh5q5pw.css';
import '../../css/b/blhbfu2kz.css';
import '../../css/m/mdtx_cbtm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="ey-iqibqg"/><path class="fivh5q5pw"/><path class="blhbfu2kz"/><path class="mdtx_cbtm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:spotify" {...props}></Icon>
