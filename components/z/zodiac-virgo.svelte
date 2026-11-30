<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/j_v5ttqwr.css';
import '../../css/r/rwyw3bb8e.css';
import '../../css/m/mqmcnybfg.css';
import '../../css/o/ou5fa7bzq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="j_v5ttqwr"/><path class="rwyw3bb8e"/><path class="mqmcnybfg"/><path class="ou5fa7bzq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:zodiac-virgo" {...props}></Icon>
