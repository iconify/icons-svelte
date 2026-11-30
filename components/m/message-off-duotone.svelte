<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kbi__8bvq.css';
import '../../css/s/sxs-rfblv.css';
import '../../css/q/q-31pobbi.css';
import '../../css/w/wlnpkzbea.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kbi__8bvq"/><path class="sxs-rfblv"/><path class="q-31pobbi"/><path class="wlnpkzbea"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:message-off-duotone" {...props}></Icon>
