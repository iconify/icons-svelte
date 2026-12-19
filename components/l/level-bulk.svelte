<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/ap2ilbblh.css';
import '../../css/i/iycy6gbqg.css';
import '../../css/v/vcffejc0p.css';
import '../../css/k/kbb09wybt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ap2ilbblh"/><path class="iycy6gbqg"/><path class="vcffejc0p"/><path class="kbb09wybt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:level-bulk" {...props}></Icon>
