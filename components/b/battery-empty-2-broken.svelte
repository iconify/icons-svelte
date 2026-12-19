<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h9gpc3too.css';
import '../../css/y/ywa1l_bxk.css';
import '../../css/w/wd-euub-d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h9gpc3too"/><path class="ywa1l_bxk"/><path class="wd-euub-d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:battery-empty-2-broken" {...props}></Icon>
