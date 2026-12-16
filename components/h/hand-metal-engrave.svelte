<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/p4kpubd1n.css';
import '../../css/y/yfl0vdrcy.css';
import '../../css/l/l82b48b_t.css';
import '../../css/f/fro27xbky.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="p4kpubd1n"/><path class="wm-shadow yfl0vdrcy"/><path class="l82b48b_t"/><path class="fro27xbky"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hand-metal-engrave" {...props}></Icon>
