<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hxuoq2znr.css';
import '../../css/w/wr5op1b0a.css';
import '../../css/p/p_1g7dsgg.css';
import '../../css/w/w5brfqcut.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hxuoq2znr"/><path class="wr5op1b0a"/><path class="p_1g7dsgg"/><path class="w5brfqcut"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:text-italic-broken" {...props}></Icon>
