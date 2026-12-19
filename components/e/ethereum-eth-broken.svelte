<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/p/pzi1hwugz.css';
import '../../css/h/hfu_veb1g.css';
import '../../css/h/hnahplbjr.css';
import '../../css/z/zgl8huc4q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="pzi1hwugz"/><path class="hfu_veb1g"/><path class="hnahplbjr"/><path class="zgl8huc4q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ethereum-eth-broken" {...props}></Icon>
