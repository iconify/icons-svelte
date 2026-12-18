<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/r74nz77gr.css';
import '../../css/l/lw3t3k-iy.css';
import '../../css/e/evwky6boe.css';
import '../../css/i/ii66erbgl.css';
import '../../css/g/g5wt2nm9k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="r74nz77gr"/><line x1="4" x2="20" y1="9" y2="9"/><circle class="lw3t3k-iy"/><circle class="evwky6boe"/><circle class="ii66erbgl"/><line x1="8" x2="16" y1="11.75" y2="11.75"/><rect class="g5wt2nm9k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:oven" {...props}></Icon>
