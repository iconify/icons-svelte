<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/hmt12pb6f.css';
import '../../css/f/fgw0mhb0k.css';
import '../../css/m/mum2vq3xt.css';
import '../../css/p/pc_b6na8b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="hmt12pb6f"/><path class="fgw0mhb0k wm-k"/><path class="mum2vq3xt wm-k"/><path class="pc_b6na8b wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:rose-bouquet-sketch" {...props}></Icon>
