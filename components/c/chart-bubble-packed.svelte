<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c05bm7a3r.css';
import '../../css/b/beq_y0bgq.css';
import '../../css/u/u3-mtjbqt.css';
import '../../css/r/rj3nvnbvq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="c05bm7a3r"/><circle class="beq_y0bgq"/><circle class="u3-mtjbqt"/><circle class="rj3nvnbvq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chart-bubble-packed" {...props}></Icon>
