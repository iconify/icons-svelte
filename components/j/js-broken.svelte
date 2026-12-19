<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/d/dfukdpbpw.css';
import '../../css/u/ul7pxmdmc.css';
import '../../css/r/r_pm25b0m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="dfukdpbpw"/><path class="ul7pxmdmc"/><path class="r_pm25b0m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:js-broken" {...props}></Icon>
