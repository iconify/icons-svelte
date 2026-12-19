<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/q/qv4t-c5he.css';
import '../../css/t/ty2t0acal.css';
import '../../css/l/lybhembuc.css';
import '../../css/l/lmem_cc-z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qv4t-c5he"/><path class="ty2t0acal"/><path class="lybhembuc"/><path class="lmem_cc-z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:quote-down-outline" {...props}></Icon>
