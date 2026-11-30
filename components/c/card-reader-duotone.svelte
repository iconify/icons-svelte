<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kste-rbxx.css';
import '../../css/b/bb8o8s4ta.css';
import '../../css/a/amylg02cv.css';
import '../../css/p/pkjrkhgdy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kste-rbxx"/><path class="bb8o8s4ta"/><path class="kste-rbxx"/><path class="amylg02cv"/><path class="pkjrkhgdy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:card-reader-duotone" {...props}></Icon>
