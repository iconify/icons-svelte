<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i-r--m14x.css';
import '../../css/y/yd-vrw0wi.css';
import '../../css/c/chn6mibow.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i-r--m14x"/><path class="yd-vrw0wi"/><path class="chn6mibow"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:map-2-twotone" {...props}></Icon>
