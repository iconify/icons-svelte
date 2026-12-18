<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xocew51ph.css';
import '../../css/f/fn466qcjj.css';
import '../../css/r/rf2iq2_-s.css';
import '../../css/u/u1s7m-b_j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xocew51ph"/><path class="fn466qcjj"/><line x1="12" x2="12" y1="10" y2="5.5"/><circle class="rf2iq2_-s"/><path class="u1s7m-b_j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:telemetry" {...props}></Icon>
