<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/ajgdvbcwp.css';
import '../../css/s/stnfwhexn.css';
import '../../css/f/f1vpsbbll.css';
import '../../css/y/y0vvatb-r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ajgdvbcwp"/><path class="stnfwhexn wm-a"/><path class="f1vpsbbll"/><path class="wm-a y0vvatb-r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:forklift-duo" {...props}></Icon>
