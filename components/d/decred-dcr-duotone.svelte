<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/m/my-0f5bhp.css';
import '../../css/u/us2n77fkt.css';
import '../../css/d/dlz1vsw1m.css';
import '../../css/p/plt3i3oco.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="my-0f5bhp"/><path class="us2n77fkt"/></g><path class="dlz1vsw1m"/><path class="plt3i3oco"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:decred-dcr-duotone" {...props}></Icon>
