<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/g/gkfw04xjv.css';
import '../../css/l/lx-i9rv8d.css';
import '../../css/q/q3pkzj0fo.css';
import '../../css/c/ce2bc5baw.css';
import '../../css/p/psvr0tvas.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="gkfw04xjv"/><path class="lx-i9rv8d wm-k"/><path class="q3pkzj0fo wm-a"/><path class="ce2bc5baw wm-k"/><path class="psvr0tvas wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-output-sketch" {...props}></Icon>
