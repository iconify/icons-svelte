<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nnvtegbou.css';
import '../../css/j/jz72b0bjg.css';
import '../../css/w/w696b0z5c.css';
import '../../css/f/f-e7xcgmp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nnvtegbou"/><path class="jz72b0bjg"/><path class="w696b0z5c"/><path class="f-e7xcgmp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:volume-up-broken" {...props}></Icon>
