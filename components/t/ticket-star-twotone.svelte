<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xgc2ttbtk.css';
import '../../css/t/tl0cws_xh.css';
import '../../css/d/dfwvd002i.css';
import '../../css/z/zx_e8abjn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xgc2ttbtk"/><path class="tl0cws_xh"/><path class="dfwvd002i"/><path class="zx_e8abjn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ticket-star-twotone" {...props}></Icon>
