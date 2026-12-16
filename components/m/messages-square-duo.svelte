<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g-u2m1b3c.css';
import '../../css/p/ptgkjacwa.css';
import '../../css/z/zn7q-ccnq.css';
import '../../css/m/m883d4bwv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="g-u2m1b3c"/><path class="ptgkjacwa wm-a"/><path class="wm-a zn7q-ccnq"/><path class="m883d4bwv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:messages-square-duo" {...props}></Icon>
