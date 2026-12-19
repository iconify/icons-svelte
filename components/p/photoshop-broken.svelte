<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xucbutgcp.css';
import '../../css/r/rsdprm9bv.css';
import '../../css/m/m5izxujgs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xucbutgcp"/><path class="rsdprm9bv"/><path class="m5izxujgs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:photoshop-broken" {...props}></Icon>
