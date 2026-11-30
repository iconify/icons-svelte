<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zqasetbig.css';
import '../../css/a/axpbcy2ip.css';
import '../../css/v/vajax-0mf.css';
import '../../css/e/e7hvcz_yb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zqasetbig"/><path class="axpbcy2ip"/><path class="vajax-0mf"/><path class="e7hvcz_yb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chart-column-decreasing" {...props}></Icon>
