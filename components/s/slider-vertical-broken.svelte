<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fgygmreni.css';
import '../../css/w/wzo47nbfh.css';
import '../../css/x/xhys59bxu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fgygmreni"/><path class="wzo47nbfh"/><path class="xhys59bxu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:slider-vertical-broken" {...props}></Icon>
