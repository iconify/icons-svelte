<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/pwmf7ebxr.css';
import '../../css/y/y9_qmotbr.css';
import '../../css/a/ab7hhxbzk.css';
import '../../css/y/yw8tnzvry.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="pwmf7ebxr wm-k"/><path class="wm-shadow y9_qmotbr"/><path class="ab7hhxbzk wm-k"/><path class="wm-a yw8tnzvry"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:webhook-engrave" {...props}></Icon>
