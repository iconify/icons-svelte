<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/y-bm-6g9s.css';
import '../../css/c/cr3iw90du.css';
import '../../css/j/j3j5pbled.css';
import '../../css/t/t4vj2_bfj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="y-bm-6g9s"/><path class="cr3iw90du"/><path class="j3j5pbled"/><path class="t4vj2_bfj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:directbox-default-2" {...props}></Icon>
