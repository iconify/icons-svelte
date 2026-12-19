<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yl4lbgjwr.css';
import '../../css/g/ggp0m5biq.css';
import '../../css/x/xb389lb_v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yl4lbgjwr"/><path class="ggp0m5biq"/><path class="xb389lb_v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:slider-horizontal-broken" {...props}></Icon>
