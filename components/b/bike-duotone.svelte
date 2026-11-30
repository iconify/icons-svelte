<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/l/lm764bkiz.css';
import '../../css/q/qu3djnsas.css';
import '../../css/t/tf-wl_bdz.css';
import '../../css/i/iczkec07u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="lm764bkiz"/><path class="qu3djnsas"/><path class="tf-wl_bdz"/><path class="iczkec07u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bike-duotone" {...props}></Icon>
