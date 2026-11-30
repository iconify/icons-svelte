<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m85gjobke.css';
import '../../css/g/gq3xg2btq.css';
import '../../css/m/m62jd9vdd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m85gjobke"/><path class="gq3xg2btq"/><path class="m62jd9vdd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:layers-2-filled" {...props}></Icon>
