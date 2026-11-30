<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/ip_w9gb5l.css';
import '../../css/z/zkpx4iysb.css';
import '../../css/u/u0kxslbxd.css';
import '../../css/m/mhemkvj0k.css';
import '../../css/h/hhfsv1b7b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ip_w9gb5l"/><path class="zkpx4iysb"/><path class="u0kxslbxd"/><path class="mhemkvj0k"/><path class="hhfsv1b7b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:battery-charging-duotone" {...props}></Icon>
