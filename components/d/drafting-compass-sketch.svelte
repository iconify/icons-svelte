<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/r/r5saqfbaq.css';
import '../../css/j/jdtmqhlpq.css';
import '../../css/w/w2u64abph.css';
import '../../css/z/zfbcmyb6h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="r5saqfbaq wm-k"/><path class="jdtmqhlpq wm-a"/><path class="w2u64abph wm-k"/><path class="wm-a zfbcmyb6h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:drafting-compass-sketch" {...props}></Icon>
