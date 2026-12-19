<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/r/re3i00biu.css';
import '../../css/h/hl0i25bqi.css';
import '../../css/r/rh9cileug.css';
import '../../css/s/s01n04uax.css';
import '../../css/u/uu05kdb0k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="re3i00biu"/><path class="hl0i25bqi"/><path class="rh9cileug"/></g><path class="s01n04uax"/><path class="uu05kdb0k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:call-outgoing-duotone" {...props}></Icon>
