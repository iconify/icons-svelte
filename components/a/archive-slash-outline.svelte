<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cir84wb_f.css';
import '../../css/l/llcddxb8h.css';
import '../../css/u/urv8rrysa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cir84wb_f"/><path class="llcddxb8h"/><path class="urv8rrysa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:archive-slash-outline" {...props}></Icon>
