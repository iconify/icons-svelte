<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/u9-szg8xe.css';
import '../../css/s/s-41x2d_g.css';
import '../../css/m/m_v41abnt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="u9-szg8xe"/><path class="s-41x2d_g"/><path class="m_v41abnt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:security-card-bulk" {...props}></Icon>
