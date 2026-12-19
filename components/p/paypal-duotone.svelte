<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/c/cb956rblw.css';
import '../../css/u/ugcr08b1k.css';
import '../../css/r/rnhf3hb_f.css';
import '../../css/e/ev-4s0k8d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="cb956rblw"/><path class="ugcr08b1k"/></g><path class="rnhf3hb_f"/><path class="ev-4s0k8d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:paypal-duotone" {...props}></Icon>
