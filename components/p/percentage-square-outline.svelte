<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ew6244cld.css';
import '../../css/l/l_j1t-z8p.css';
import '../../css/n/nn7q_fbyp.css';
import '../../css/f/ffga_qbmv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ew6244cld"/><path class="l_j1t-z8p"/><path class="nn7q_fbyp"/><path class="ffga_qbmv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:percentage-square-outline" {...props}></Icon>
