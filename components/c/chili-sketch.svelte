<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/x/xy2hf6byp.css';
import '../../css/y/yrppj-qxd.css';
import '../../css/q/q6s33vbvv.css';
import '../../css/k/kvretqlns.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k xy2hf6byp"/><path class="wm-a yrppj-qxd"/><path class="q6s33vbvv wm-k"/><path class="kvretqlns wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:chili-sketch" {...props}></Icon>
