<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gfys-p5ma.css';
import '../../css/c/cklwgcw1a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gfys-p5ma"/><line x1="10.5" x2="10.5" y1="5" y2="17.5"/><line x1="13.5" x2="13.5" y1="5" y2="17.5"/><path class="cklwgcw1a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:waterfall" {...props}></Icon>
