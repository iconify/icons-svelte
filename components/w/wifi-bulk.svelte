<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/ln66m5bjl.css';
import '../../css/m/mxryyw84o.css';
import '../../css/v/v6hw0_bwb.css';
import '../../css/m/mhzhbrbjx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ln66m5bjl"/><path class="mxryyw84o"/><path class="v6hw0_bwb"/><path class="mhzhbrbjx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wifi-bulk" {...props}></Icon>
