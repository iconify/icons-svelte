<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/br_i0dbwb.css';
import '../../css/r/r0ol99b_o.css';
import '../../css/l/lrc_m8b-f.css';
import '../../css/a/aeer5x4ni.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="br_i0dbwb"/><path class="r0ol99b_o"/><path class="lrc_m8b-f"/><path class="aeer5x4ni"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:microscope-bold" {...props}></Icon>
