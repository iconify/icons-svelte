<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/rqkez1znf.css';
import '../../css/r/rj294kboe.css';
import '../../css/m/m5e4ylblh.css';
import '../../css/r/ry_n2qukp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rqkez1znf"/><path class="rj294kboe"/><path class="m5e4ylblh"/><path class="ry_n2qukp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:cloud-fog-bold" {...props}></Icon>
