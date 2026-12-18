<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gy4eh5b3h.css';
import '../../css/b/bkvxchb8l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gy4eh5b3h"/><line x1="10.5" x2="10.5" y1="3" y2="18"/><path class="bkvxchb8l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:golf" {...props}></Icon>
