<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/u2f02abkn.css';
import '../../css/f/fxctnac1v.css';
import '../../css/x/x3mlwbbww.css';
import '../../css/g/gwcgtbjoc.css';
import '../../css/w/wur58bcbg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="u2f02abkn"/><path class="fxctnac1v wm-k"/><path class="wm-s x3mlwbbww"/><path class="gwcgtbjoc wm-k"/><path class="wm-s wur58bcbg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:droplet-off-sketch" {...props}></Icon>
