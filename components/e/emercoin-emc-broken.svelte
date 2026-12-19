<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ub8i_wb2y.css';
import '../../css/g/g5s738u_w.css';
import '../../css/d/d-r9l4d2j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ub8i_wb2y"/><path class="g5s738u_w"/><path class="d-r9l4d2j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:emercoin-emc-broken" {...props}></Icon>
