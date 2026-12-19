<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/z/z_5iz8tor.css';
import '../../css/n/nyyyfeblm.css';
import '../../css/t/thnm2xk8u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="z_5iz8tor"/><path class="nyyyfeblm"/></g><path class="thnm2xk8u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:share-2-duotone" {...props}></Icon>
