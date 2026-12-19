<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sfz758big.css';
import '../../css/x/xf-4ak9cn.css';
import '../../css/v/vyfji4bej.css';
import '../../css/d/dw_hnerfh.css';
import '../../css/d/d46hxbn5o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sfz758big"/><path class="xf-4ak9cn"/><path class="vyfji4bej"/><path class="dw_hnerfh"/><path class="d46hxbn5o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:notification-status-broken" {...props}></Icon>
