<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/q/qkx69l48y.css';
import '../../css/l/l9yi2vbdz.css';
import '../../css/k/kx584pbfu.css';
import '../../css/m/mggfrm65c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="qkx69l48y"/><path class="l9yi2vbdz wm-a"/><path class="kx584pbfu wm-k"/><path class="mggfrm65c wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-sync-sketch" {...props}></Icon>
