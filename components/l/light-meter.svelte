<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/otzbzwb-m.css';
import '../../css/l/l1q4dwbzi.css';
import '../../css/m/m-c0geb2m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="otzbzwb-m"/><path class="l1q4dwbzi"/><rect class="m-c0geb2m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:light-meter" {...props}></Icon>
