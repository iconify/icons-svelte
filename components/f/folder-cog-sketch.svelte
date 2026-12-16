<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/m/mta0ogbhc.css';
import '../../css/e/eo003ew6s.css';
import '../../css/a/aep6s-bkl.css';
import '../../css/p/pl_0yfcrs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="mta0ogbhc"/><path class="eo003ew6s wm-k"/><path class="aep6s-bkl wm-k"/><path class="pl_0yfcrs wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-cog-sketch" {...props}></Icon>
