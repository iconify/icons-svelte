<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h01tyzbfu.css';
import '../../css/w/w5vo61bxp.css';
import '../../css/m/mp8c9ub0r.css';
import '../../css/h/hkm_mrrzu.css';
import '../../css/p/p6q_u-fxz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="w5vo61bxp"/><path class="mp8c9ub0r"/><path class="hkm_mrrzu"/><path class="p6q_u-fxz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:more-vertical-square" {...props}></Icon>
