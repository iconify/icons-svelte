<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gp_8x1bzb.css';
import '../../css/c/com_qxfmn.css';
import '../../css/j/jwzj7cnbl.css';
import '../../css/k/k5xsogbee.css';
import '../../css/n/n-gu3ybuv.css';
import '../../css/m/mea3v9buj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="com_qxfmn"/><path class="jwzj7cnbl"/><path class="k5xsogbee"/><path class="n-gu3ybuv"/><path class="mea3v9buj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chart-bar-ai" {...props}></Icon>
