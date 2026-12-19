<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/g/g5gjscb9s.css';
import '../../css/s/sptai_g7r.css';
import '../../css/d/dy547ob8n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="g5gjscb9s"/><path class="sptai_g7r"/></g><path class="dy547ob8n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-up-duotone" {...props}></Icon>
