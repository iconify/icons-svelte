<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fw4cm6bej.css';
import '../../css/k/k4bvdn06c.css';
import '../../css/d/dxv0jpblc.css';
import '../../css/d/dc5vknbtb.css';
import '../../css/h/hx0ixkvnt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fw4cm6bej"/><path class="k4bvdn06c"/><path class="dxv0jpblc"/><path class="dc5vknbtb"/><path class="hx0ixkvnt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-money" {...props}></Icon>
