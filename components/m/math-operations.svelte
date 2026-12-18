<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/w8r3s9m0q.css';
import '../../css/t/t4py-acdz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w8r3s9m0q"/><line x1="13.5" x2="20.5" y1="7" y2="7"/><path class="t4py-acdz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:math-operations" {...props}></Icon>
