<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/d/d1-63ob8i.css';
import '../../css/r/r1zc4k1lf.css';
import '../../css/v/v40plcb0o.css';
import '../../css/h/hxxtk056v.css';
import '../../css/z/zkkmjm0ev.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="d1-63ob8i"/><path class="r1zc4k1lf"/><path class="v40plcb0o"/><path class="hxxtk056v"/><path class="zkkmjm0ev"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:clipboard-export" {...props}></Icon>
