<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/inv_mmbwa.css';
import '../../css/a/akc8_ccth.css';
import '../../css/l/l9phfdblv.css';
import '../../css/r/rs6p9owkq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="inv_mmbwa"/><path class="akc8_ccth wm-a"/><path class="l9phfdblv wm-k"/><path class="rs6p9owkq wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-git-sketch" {...props}></Icon>
