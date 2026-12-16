<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/i-pns0bnm.css';
import '../../css/z/zlke4bbod.css';
import '../../css/e/eaipqjtzd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="i-pns0bnm"/><path class="wm-k zlke4bbod"/><path class="eaipqjtzd wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:file-badge-sketch" {...props}></Icon>
