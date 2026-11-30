<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/ak-svrktc.css';
import '../../css/l/lcf8j-but.css';
import '../../css/i/i1b595blc.css';
import '../../css/s/slpqttbkl.css';
import '../../css/p/pi-ke8b9p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ak-svrktc"/><path class="lcf8j-but"/><path class="lcf8j-but"/><path class="i1b595blc"/><path class="slpqttbkl"/><path class="pi-ke8b9p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:swatches-duotone" {...props}></Icon>
