<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/r422giyxl.css';
import '../../css/e/ej9y5sbgv.css';
import '../../css/o/olmd-obfb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="r422giyxl"/><path class="ej9y5sbgv"/><path class="olmd-obfb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:pen-tool-bold" {...props}></Icon>
