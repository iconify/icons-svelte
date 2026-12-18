<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jhzqrtkoz.css';
import '../../css/j/jjabdwb4o.css';
import '../../css/p/pj1gdwlux.css';
import '../../css/f/fa0dtp9-l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jhzqrtkoz"/><path class="jjabdwb4o"/><path class="pj1gdwlux"/><path class="fa0dtp9-l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:rotate-3d" {...props}></Icon>
