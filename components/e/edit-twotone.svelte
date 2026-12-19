<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wl_38cf-r.css';
import '../../css/r/ry3iv-6lf.css';
import '../../css/u/u4hebrb6g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wl_38cf-r"/><path class="ry3iv-6lf"/><path class="u4hebrb6g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:edit-twotone" {...props}></Icon>
