<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jz72b0bjg.css';
import '../../css/w/w696b0z5c.css';
import '../../css/n/nnvtegbou.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jz72b0bjg"/><path class="w696b0z5c"/><path class="nnvtegbou"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:volume-low-broken" {...props}></Icon>
