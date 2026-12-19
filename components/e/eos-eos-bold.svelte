<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/e1fgo1b4y.css';
import '../../css/w/we0v54amc.css';
import '../../css/d/djhxreb6k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e1fgo1b4y"/><path class="we0v54amc"/><path class="djhxreb6k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:eos-eos-bold" {...props}></Icon>
