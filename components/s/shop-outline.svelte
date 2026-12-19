<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/v/vc6ui13pk.css';
import '../../css/y/yrhzi7b4k.css';
import '../../css/v/vx2d60b-j.css';
import '../../css/g/gylyy5bwl.css';
import '../../css/l/lcidezb8y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vc6ui13pk"/><path class="yrhzi7b4k"/><path class="vx2d60b-j"/><path class="gylyy5bwl"/><path class="lcidezb8y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shop-outline" {...props}></Icon>
