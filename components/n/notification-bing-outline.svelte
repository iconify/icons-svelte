<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/g7dzh7b6e.css';
import '../../css/u/ulv62_cdx.css';
import '../../css/i/i_t4m406p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g7dzh7b6e"/><path class="ulv62_cdx"/><path class="i_t4m406p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:notification-bing-outline" {...props}></Icon>
