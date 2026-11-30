<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lfj4aabax.css';
import '../../css/e/e4dlu1beq.css';
import '../../css/h/h7nz00b-r.css';
import '../../css/m/mdusx5buj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="lfj4aabax"/><path class="e4dlu1beq"/><path class="h7nz00b-r"/><path class="mdusx5buj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:award-filled" {...props}></Icon>
