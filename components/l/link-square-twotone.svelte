<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/n/n7ydpn4_o.css';
import '../../css/t/t1y_epj5c.css';
import '../../css/q/qkllh3m2d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><g class="n52mgrb1s"><path class="n7ydpn4_o"/><path class="t1y_epj5c"/></g><path class="qkllh3m2d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:link-square-twotone" {...props}></Icon>
