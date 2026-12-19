<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/ddx28hbbj.css';
import '../../css/u/uorc4bcwc.css';
import '../../css/y/yoz6efbyt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ddx28hbbj"/><path class="uorc4bcwc"/><path class="yoz6efbyt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:slider-vertical-2-bold" {...props}></Icon>
