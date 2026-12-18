<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mt2khwbft.css';
import '../../css/q/q12b1wb9h.css';
import '../../css/l/l5twcvbqs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mt2khwbft"/><circle class="q12b1wb9h"/><path class="l5twcvbqs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:grasshopper" {...props}></Icon>
