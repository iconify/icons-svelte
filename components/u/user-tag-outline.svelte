<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/eo1caabyd.css';
import '../../css/s/sjtkm0bla.css';
import '../../css/v/vcxdrjsgc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="eo1caabyd"/><path class="sjtkm0bla"/><path class="vcxdrjsgc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-tag-outline" {...props}></Icon>
