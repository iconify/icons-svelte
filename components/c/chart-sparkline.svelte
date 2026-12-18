<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gpuh-gz7n.css';
import '../../css/m/mgyr7zbsk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gpuh-gz7n"/><circle class="mgyr7zbsk"/><line x1="3" x2="21" y1="19.5" y2="19.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chart-sparkline" {...props}></Icon>
