<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yc12vib0p.css';
import '../../css/d/d5xqittvy.css';
import '../../css/e/ecuh0rbpp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yc12vib0p"/><path class="yc12vib0p"/><path class="d5xqittvy"/><path class="ecuh0rbpp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:beef-duotone" {...props}></Icon>
