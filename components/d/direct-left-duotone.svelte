<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/y/yvnkuyh_e.css';
import '../../css/g/gp1fsgbay.css';
import '../../css/i/ipa2pcbxa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="yvnkuyh_e"/><path class="gp1fsgbay"/></g><path class="ipa2pcbxa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-left-duotone" {...props}></Icon>
