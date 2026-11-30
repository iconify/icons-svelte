<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kpg7o_brl.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/z/z94e_fcly.css';
import '../../css/v/vvveltu3d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kpg7o_brl"/><path class="boz1ay-3b"/><path class="z94e_fcly"/><path class="vvveltu3d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:file-lock" {...props}></Icon>
