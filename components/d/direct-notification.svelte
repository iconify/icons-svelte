<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fvfuc-jrm.css';
import '../../css/m/mvx2gt37q.css';
import '../../css/d/dd4jqlbvr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fvfuc-jrm"/><path class="mvx2gt37q"/><path class="dd4jqlbvr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-notification" {...props}></Icon>
