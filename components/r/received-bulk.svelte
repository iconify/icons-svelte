<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/z_6n1gbbr.css';
import '../../css/y/yrb0e4b-m.css';
import '../../css/x/x4edmvb7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="z_6n1gbbr"/><path class="yrb0e4b-m"/><path class="x4edmvb7u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:received-bulk" {...props}></Icon>
