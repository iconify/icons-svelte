<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/i_ckwjjpd.css';
import '../../css/r/r2a14bb_k.css';
import '../../css/b/bzdzmhb8n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="i_ckwjjpd wm-a"/><path class="r2a14bb_k wm-k"/><path class="bzdzmhb8n wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:tv-minimal-sketch" {...props}></Icon>
