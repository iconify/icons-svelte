<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/bxnrejcyt.css';
import '../../css/b/b_ei6zb_z.css';
import '../../css/e/ea8_x_f2x.css';
import '../../css/m/m9koymp5j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bxnrejcyt"/><path class="b_ei6zb_z"/><path class="ea8_x_f2x"/><path class="m9koymp5j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:notification-status-bulk" {...props}></Icon>
