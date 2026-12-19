<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/ioz7bxb5f.css';
import '../../css/d/dgm4d22-d.css';
import '../../css/u/ut35r_b-t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ioz7bxb5f"/><path class="dgm4d22-d"/><path class="ut35r_b-t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:mobile-outline" {...props}></Icon>
