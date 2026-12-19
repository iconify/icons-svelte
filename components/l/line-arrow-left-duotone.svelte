<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/c/c221-se9n.css';
import '../../css/j/jkx_m3b-l.css';
import '../../css/v/vpo2-u3aw.css';
import '../../css/a/asu96ybvv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="c221-se9n"/><path class="jkx_m3b-l"/></g><path class="vpo2-u3aw"/><path class="asu96ybvv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:line-arrow-left-duotone" {...props}></Icon>
