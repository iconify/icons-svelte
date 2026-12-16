<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/t/tphtribzx.css';
import '../../css/a/am9rhiblc.css';
import '../../css/d/dnv_lbmxg.css';
import '../../css/o/ob6pd_r6t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="tphtribzx"/><path class="am9rhiblc wm-a"/><path class="dnv_lbmxg wm-k"/><path class="ob6pd_r6t wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-kanban-sketch" {...props}></Icon>
