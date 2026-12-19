<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/xgmvxl2bo.css';
import '../../css/p/ps-6egowf.css';
import '../../css/p/pu_mqvbnu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xgmvxl2bo"/><path class="ps-6egowf"/><path class="pu_mqvbnu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-zoom-out-2-outline" {...props}></Icon>
