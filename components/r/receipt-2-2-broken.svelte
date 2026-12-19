<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/oiw3trb_s.css';
import '../../css/v/vamzl7b2z.css';
import '../../css/x/x-hapkezi.css';
import '../../css/m/mglveghgd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="oiw3trb_s"/><path class="vamzl7b2z"/><path class="x-hapkezi"/><path class="mglveghgd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:receipt-2-2-broken" {...props}></Icon>
