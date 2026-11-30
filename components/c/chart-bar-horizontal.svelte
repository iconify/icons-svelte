<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gp_8x1bzb.css';
import '../../css/l/lrxycybwx.css';
import '../../css/m/mqx2fxb5j.css';
import '../../css/h/h1xuq_ven.css';
import '../../css/d/d_488z_av.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="lrxycybwx"/><path class="mqx2fxb5j"/><path class="h1xuq_ven"/><path class="d_488z_av"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chart-bar-horizontal" {...props}></Icon>
