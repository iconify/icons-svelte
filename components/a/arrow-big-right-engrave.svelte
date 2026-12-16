<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/r/rd_j34bvo.css';
import '../../css/z/z9w5pfbdy.css';
import '../../css/r/ry7l5732u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="rd_j34bvo"/><path class="wm-shadow z9w5pfbdy"/><path class="ry7l5732u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:arrow-big-right-engrave" {...props}></Icon>
