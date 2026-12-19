<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/k/k_p-q-bxo.css';
import '../../css/x/xsnu1-8nb.css';
import '../../css/z/zfmu1kbqn.css';
import '../../css/h/h9d1x61le.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="k_p-q-bxo"/><path class="xsnu1-8nb"/></g><path class="zfmu1kbqn"/><path class="h9d1x61le"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:dash-dash-duotone" {...props}></Icon>
