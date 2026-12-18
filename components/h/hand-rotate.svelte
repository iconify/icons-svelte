<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k6g1jgnze.css';
import '../../css/i/iy03scbyy.css';
import '../../css/m/m7kd8ooxz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k6g1jgnze"/><line x1="11" x2="11" y1="14.5" y2="16.75"/><path class="iy03scbyy"/><path class="m7kd8ooxz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hand-rotate" {...props}></Icon>
