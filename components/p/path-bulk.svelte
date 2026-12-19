<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/bn15e9_9z.css';
import '../../css/t/tznr45bjm.css';
import '../../css/x/x0tz-fz6a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bn15e9_9z"/><path class="tznr45bjm"/><path class="x0tz-fz6a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:path-bulk" {...props}></Icon>
