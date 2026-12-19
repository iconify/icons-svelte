<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/yrr32bbux.css';
import '../../css/a/a03byw24p.css';
import '../../css/c/cir84wb_f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yrr32bbux"/><path class="a03byw24p"/><path class="cir84wb_f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shield-slash-outline" {...props}></Icon>
