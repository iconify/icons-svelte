<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dh17gvbhp.css';
import '../../css/m/mrn31ub0w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dh17gvbhp"/><line x1="7" x2="17" y1="15.5" y2="15.5"/><path class="mrn31ub0w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:soundbar" {...props}></Icon>
