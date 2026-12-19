<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/j3q31obpi.css';
import '../../css/i/iy-embczi.css';
import '../../css/l/lrc_m8b-f.css';
import '../../css/p/p8f-ksbpe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="j3q31obpi"/><path class="iy-embczi"/><path class="lrc_m8b-f"/><path class="p8f-ksbpe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:microscope-bulk" {...props}></Icon>
