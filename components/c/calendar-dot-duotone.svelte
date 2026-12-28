<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/k/k_xr58bwc.css';
import '../../css/p/p3poopb-f.css';
import '../../css/v/vr29_zb-u.css';
import '../../css/o/oqdy_ubyq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="k_xr58bwc"/><path class="p3poopb-f"/><path class="vr29_zb-u"/><path class="oqdy_ubyq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:calendar-dot-duotone" {...props}></Icon>
