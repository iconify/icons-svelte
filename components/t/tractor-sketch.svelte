<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/cw60nqfkw.css';
import '../../css/b/bqtaa_a1v.css';
import '../../css/x/xotjt4big.css';
import '../../css/r/r1i6qj3yh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="cw60nqfkw"/><path class="bqtaa_a1v wm-k"/><path class="wm-k xotjt4big"/><path class="r1i6qj3yh wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:tractor-sketch" {...props}></Icon>
