<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/jj3ltbbfk.css';
import '../../css/j/j-ubu5xen.css';
import '../../css/r/rvs61c2cp.css';
import '../../css/z/zeoih0b-i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jj3ltbbfk"/><path class="j-ubu5xen"/><path class="rvs61c2cp"/><path class="zeoih0b-i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:signpost-bulk" {...props}></Icon>
