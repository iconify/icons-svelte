<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qd41ahbws.css';
import '../../css/v/vwovzbbdk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qd41ahbws"/><line x1="7.5" x2="16.5" y1="7" y2="7"/><line x1="7.5" x2="16.5" y1="11.75" y2="11.75"/><path class="vwovzbbdk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:parking-sensor" {...props}></Icon>
