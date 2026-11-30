<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/d/d5t4g0b0x.css';
import '../../css/h/h7i_lgrlt.css';
import '../../css/o/oqeunrbqb.css';
import '../../css/j/jpvnn-b5h.css';
import '../../css/r/rz7nx2bxz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="d5t4g0b0x"/><path class="h7i_lgrlt"/><path class="oqeunrbqb"/><path class="jpvnn-b5h"/><path class="rz7nx2bxz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:diameter-duotone" {...props}></Icon>
