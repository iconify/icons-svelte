<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/e8z85fbbl.css';
import '../../css/y/ytf5vu8ku.css';
import '../../css/h/hpzzwhbfu.css';
import '../../css/s/sqh3c50mp.css';
import '../../css/s/sfryzzoev.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="e8z85fbbl wm-k"/><path class="wm-a ytf5vu8ku"/><path class="hpzzwhbfu wm-shadow"/><path class="sqh3c50mp wm-k"/><path class="sfryzzoev wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:wallet-minimal-engrave" {...props}></Icon>
