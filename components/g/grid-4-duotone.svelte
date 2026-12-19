<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/k/kpr7t703g.css';
import '../../css/c/chm_0_mrt.css';
import '../../css/g/g7faa2bnd.css';
import '../../css/q/qdn37bcam.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="kpr7t703g"/><path class="chm_0_mrt"/></g><path class="g7faa2bnd"/><path class="qdn37bcam"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:grid-4-duotone" {...props}></Icon>
