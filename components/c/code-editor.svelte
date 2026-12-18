<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/ji76vwbno.css';
import '../../css/g/gt_8xye9t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ji76vwbno"/><line x1="2.5" x2="21.5" y1="8.5" y2="8.5"/><path class="gt_8xye9t"/><line x1="13" x2="11" y1="11.5" y2="17"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:code-editor" {...props}></Icon>
