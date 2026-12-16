<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/q/qc3-xj6-i.css';
import '../../css/m/mxdv7qadd.css';
import '../../css/h/hpbxmhb5n.css';
import '../../css/c/c9c98qbqi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="qc3-xj6-i wm-deco"/><path class="mxdv7qadd wm-k"/><path class="hpbxmhb5n wm-k"/><path class="c9c98qbqi wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:lamp-floor-sketch" {...props}></Icon>
