<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l_1t9hbsm.css';
import '../../css/a/asr2s27ji.css';
import '../../css/t/tpqxt6bzi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="3" y2="21"/><rect class="l_1t9hbsm"/><rect class="asr2s27ji"/><rect class="tpqxt6bzi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chart-bar-diverging" {...props}></Icon>
