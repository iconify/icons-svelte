<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/ekgl6qb8f.css';
import '../../css/v/vpeqygblq.css';
import '../../css/e/e_9cfvk2r.css';
import '../../css/f/fmyh7nblz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ekgl6qb8f"/><circle class="vpeqygblq"/><circle class="e_9cfvk2r"/><line x1="16" x2="18.5" y1="8.25" y2="8.25"/><line x1="16" x2="18.5" y1="11.25" y2="11.25"/><line x1="16" x2="18.5" y1="14.25" y2="14.25"/><path class="fmyh7nblz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:heat-pump" {...props}></Icon>
