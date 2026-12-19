<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cen3aibkt.css';
import '../../css/c/ctrl_yvii.css';
import '../../css/g/gshymfblm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cen3aibkt"/><path class="ctrl_yvii"/><path class="gshymfblm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:video-play-bulk" {...props}></Icon>
