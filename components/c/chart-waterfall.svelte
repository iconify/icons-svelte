<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gp_8x1bzb.css';
import '../../css/c/com_qxfmn.css';
import '../../css/j/jgw-fubtm.css';
import '../../css/s/szbf8bc0t.css';
import '../../css/z/zd9vm-buv.css';
import '../../css/o/o8cdkyegc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="com_qxfmn"/><path class="jgw-fubtm"/><path class="szbf8bc0t"/><path class="zd9vm-buv"/><path class="o8cdkyegc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chart-waterfall" {...props}></Icon>
