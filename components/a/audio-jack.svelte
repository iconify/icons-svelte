<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gg7p7jjhb.css';
import '../../css/m/mgdp1pz8x.css';
import '../../css/s/so-kkeban.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gg7p7jjhb"/><line x1="10.5" x2="13.5" y1="7.5" y2="7.5"/><rect class="mgdp1pz8x"/><path class="so-kkeban"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:audio-jack" {...props}></Icon>
