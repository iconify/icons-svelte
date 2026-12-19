<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vtxuyznuf.css';
import '../../css/j/j4--b5u2o.css';
import '../../css/i/imb1_vbcb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vtxuyznuf"/><path class="j4--b5u2o"/><path class="imb1_vbcb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:forward-square-broken" {...props}></Icon>
