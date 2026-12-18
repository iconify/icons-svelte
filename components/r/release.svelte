<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nclji64da.css';
import '../../css/n/no2zh0bil.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nclji64da"/><line x1="12" x2="12" y1="17" y2="3.5"/><path class="no2zh0bil"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:release" {...props}></Icon>
