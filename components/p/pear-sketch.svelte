<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/y/yf2ffx51d.css';
import '../../css/s/s9z1ebcsj.css';
import '../../css/v/vbmuvtb-q.css';
import '../../css/x/xlp0phbso.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="yf2ffx51d"/><path class="s9z1ebcsj wm-a"/><path class="vbmuvtb-q wm-k"/><path class="wm-a xlp0phbso"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:pear-sketch" {...props}></Icon>
