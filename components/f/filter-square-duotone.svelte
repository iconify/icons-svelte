<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/v/v3p8sabck.css';
import '../../css/h/hl04z0alz.css';
import '../../css/e/et5xulbks.css';
import '../../css/g/g7faa2bnd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="v3p8sabck"/><path class="hl04z0alz"/></g><path class="et5xulbks"/><path class="g7faa2bnd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:filter-square-duotone" {...props}></Icon>
