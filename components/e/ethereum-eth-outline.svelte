<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/k/k4yffbbsf.css';
import '../../css/o/oniz-oboe.css';
import '../../css/c/cw-xysboe.css';
import '../../css/u/uxdjqabkz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="k4yffbbsf"/><path class="oniz-oboe"/><path class="cw-xysboe"/><path class="uxdjqabkz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ethereum-eth-outline" {...props}></Icon>
