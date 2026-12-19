<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/m1vo5bb-o.css';
import '../../css/q/qodxaibrd.css';
import '../../css/v/vdnh9ko6y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m1vo5bb-o"/><path class="qodxaibrd"/><path class="vdnh9ko6y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bluetooth-2-outline" {...props}></Icon>
