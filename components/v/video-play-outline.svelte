<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ew6244cld.css';
import '../../css/e/ejjjythxd.css';
import '../../css/u/uq5n11bgb.css';
import '../../css/n/nctgrjb7x.css';
import '../../css/g/gh5-cvapx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ew6244cld"/><path class="ejjjythxd"/><path class="uq5n11bgb"/><path class="nctgrjb7x"/><path class="gh5-cvapx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:video-play-outline" {...props}></Icon>
