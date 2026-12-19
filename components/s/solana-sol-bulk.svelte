<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gy9uc8bmc.css';
import '../../css/v/v1xnorboh.css';
import '../../css/e/e0u20ybde.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gy9uc8bmc"/><path class="v1xnorboh"/><path class="e0u20ybde"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:solana-sol-bulk" {...props}></Icon>
