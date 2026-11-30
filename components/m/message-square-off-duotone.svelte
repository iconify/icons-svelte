<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/q3vjq_b6h.css';
import '../../css/f/flkwrxb6f.css';
import '../../css/s/sxs-rfblv.css';
import '../../css/g/gzk_0n7kl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="q3vjq_b6h"/><path class="flkwrxb6f"/><path class="sxs-rfblv"/><path class="gzk_0n7kl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:message-square-off-duotone" {...props}></Icon>
