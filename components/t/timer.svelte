<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/danfipb2t.css';
import '../../css/s/s6_doov1j.css';
import '../../css/p/piuju_m8o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="danfipb2t"/><path class="s6_doov1j"/><path class="piuju_m8o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:timer" {...props}></Icon>
