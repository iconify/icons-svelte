<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k1acnobav.css';
import '../../css/g/g546ch_1n.css';
import '../../css/o/ov3qpeb1f.css';
import '../../css/x/xn4zvpbmt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k1acnobav"/><path class="g546ch_1n"/><path class="ov3qpeb1f"/><path class="xn4zvpbmt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:link-broken" {...props}></Icon>
