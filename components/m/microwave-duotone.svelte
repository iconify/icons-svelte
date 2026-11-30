<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/htooc8ygo.css';
import '../../css/i/iysbe67xm.css';
import '../../css/k/kfpahiq6h.css';
import '../../css/a/aapqfdb7s.css';
import '../../css/r/rk1k3cc1h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="htooc8ygo"/><path class="htooc8ygo"/><path class="iysbe67xm"/><path class="kfpahiq6h"/><path class="aapqfdb7s"/><path class="rk1k3cc1h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:microwave-duotone" {...props}></Icon>
