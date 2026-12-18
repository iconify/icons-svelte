<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tve1tm46j.css';
import '../../css/f/fpf_kmb3x.css';
import '../../css/u/u39tr4m5g.css';
import '../../css/a/a3gp48b8p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="tve1tm46j"/><line x1="3" x2="18" y1="14.25" y2="14.25"/><path class="fpf_kmb3x"/><circle class="u39tr4m5g"/><path class="a3gp48b8p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:music-box" {...props}></Icon>
