<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/x/xlp1_x6_j.css';
import '../../css/c/chfrfdpoe.css';
import '../../css/f/fopndwvih.css';
import '../../css/x/xy7oos4bm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="xlp1_x6_j"/><path class="chfrfdpoe wm-a"/><path class="fopndwvih wm-k"/><path class="wm-a xy7oos4bm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:cassette-tape-sketch" {...props}></Icon>
