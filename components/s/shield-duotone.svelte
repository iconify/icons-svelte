<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/v/vswnzj-xc.css';
import '../../css/n/n8tefxu5x.css';
import '../../css/e/enw40ubwr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="vswnzj-xc"/><path class="n8tefxu5x"/></g><path class="enw40ubwr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shield-duotone" {...props}></Icon>
