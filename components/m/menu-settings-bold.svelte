<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/s/sonflqngx.css';
import '../../css/o/oy2zm9b1p.css';
import '../../css/r/r6mj2yb9j.css';
import '../../css/x/x63lstr1r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="sonflqngx"/><path class="oy2zm9b1p"/><path class="r6mj2yb9j"/><path class="x63lstr1r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:menu-settings-bold" {...props}></Icon>
