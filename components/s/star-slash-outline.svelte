<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/rt9p640vp.css';
import '../../css/h/hzayoqs7g.css';
import '../../css/c/cir84wb_f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rt9p640vp"/><path class="hzayoqs7g"/><path class="cir84wb_f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:star-slash-outline" {...props}></Icon>
