<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/k/kq_3i6x2l.css';
import '../../css/n/nbktsnbyt.css';
import '../../css/m/ma55k4b7y.css';
import '../../css/r/rnpd2kbvx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="kq_3i6x2l"/><path class="nbktsnbyt"/></g><path class="ma55k4b7y"/><path class="rnpd2kbvx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:folder-minus-duotone" {...props}></Icon>
