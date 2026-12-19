<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/g/g8645y3uf.css';
import '../../css/a/a5xk91bhw.css';
import '../../css/f/ftd11obkr.css';
import '../../css/t/tiiy07b5w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="g8645y3uf"/><path class="a5xk91bhw"/></g><path class="ftd11obkr"/><path class="tiiy07b5w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:glass-duotone" {...props}></Icon>
