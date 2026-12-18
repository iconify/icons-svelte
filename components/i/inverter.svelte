<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/ta4qz3cyp.css';
import '../../css/o/okdvsqb0f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ta4qz3cyp"/><line x1="4.17" x2="19.83" y1="19.83" y2="4.17"/><line x1="5" x2="11" y1="8" y2="8"/><path class="okdvsqb0f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:inverter" {...props}></Icon>
