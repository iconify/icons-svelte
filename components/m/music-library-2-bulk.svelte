<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/to8sxfbcx.css';
import '../../css/r/rcs2_lrxb.css';
import '../../css/v/vpdrn_b7q.css';
import '../../css/q/qhynhmbna.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="to8sxfbcx"/><path class="rcs2_lrxb"/><path class="vpdrn_b7q"/><path class="qhynhmbna"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:music-library-2-bulk" {...props}></Icon>
