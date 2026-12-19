<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/uxuvs8bmc.css';
import '../../css/f/fyvtux-mk.css';
import '../../css/k/k9_i_vbns.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="uxuvs8bmc"/><path class="fyvtux-mk"/><path class="k9_i_vbns"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:coin-2-bulk" {...props}></Icon>
