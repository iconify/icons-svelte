<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w3221gb-s.css';
import '../../css/l/lgpjybcmx.css';
import '../../css/k/kpnxkmbmy.css';
import '../../css/g/g4t0e3bjr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w3221gb-s"/><path class="lgpjybcmx"/><path class="kpnxkmbmy"/><path class="g4t0e3bjr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:russian-ruble-duotone" {...props}></Icon>
