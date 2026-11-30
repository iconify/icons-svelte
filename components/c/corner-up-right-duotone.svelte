<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e0lpaqbrq.css';
import '../../css/m/mqjc4ibyc.css';
import '../../css/e/enkbw2bag.css';
import '../../css/x/xm9pk0bcv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e0lpaqbrq"/><path class="mqjc4ibyc"/><path class="enkbw2bag"/><path class="xm9pk0bcv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:corner-up-right-duotone" {...props}></Icon>
