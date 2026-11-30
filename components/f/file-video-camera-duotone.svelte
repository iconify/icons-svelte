<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xutav-0sh.css';
import '../../css/h/hl3fghb-w.css';
import '../../css/f/fzd-zfwgv.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/p/p8gdr24pc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xutav-0sh"/><path class="hl3fghb-w"/><path class="fzd-zfwgv"/><path class="boz1ay-3b"/><path class="p8gdr24pc"/><path class="hl3fghb-w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:file-video-camera-duotone" {...props}></Icon>
