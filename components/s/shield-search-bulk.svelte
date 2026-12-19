<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/k/kd0wsbbgu.css';
import '../../css/y/y9-l1q6vy.css';
import '../../css/t/t7ap2xf9g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="kd0wsbbgu"/><path class="y9-l1q6vy"/><path class="t7ap2xf9g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shield-search-bulk" {...props}></Icon>
