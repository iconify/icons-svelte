<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/agl_bzb7z.css';
import '../../css/x/x5ou84b_d.css';
import '../../css/m/mds7mnb2k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="agl_bzb7z"/><path class="x5ou84b_d"/><path class="mds7mnb2k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:leaf-bulk" {...props}></Icon>
