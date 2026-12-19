<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/v/vd5yldbjy.css';
import '../../css/o/ox4pwpc1h.css';
import '../../css/x/xblepcbvn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="vd5yldbjy"/><path class="ox4pwpc1h"/></g><path class="xblepcbvn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:stop-duotone" {...props}></Icon>
