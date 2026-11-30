<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fce5y1orl.css';
import '../../css/l/lknad17nr.css';
import '../../css/w/ww7-qtgxa.css';
import '../../css/b/ba7bdy0rk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fce5y1orl"/><path class="lknad17nr"/><path class="ww7-qtgxa"/><path class="ba7bdy0rk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:section-duotone" {...props}></Icon>
