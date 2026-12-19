<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/d5pybqbcf.css';
import '../../css/p/pu_wsbbfk.css';
import '../../css/r/r8hkkpbpr.css';
import '../../css/c/cpuu75buo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="d5pybqbcf"/><path class="pu_wsbbfk"/><path class="r8hkkpbpr"/><path class="cpuu75buo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:grid-2-bulk" {...props}></Icon>
