<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yakp_xy-o.css';
import '../../css/f/f4hczz1_x.css';
import '../../css/r/ropq4jbek.css';
import '../../css/w/wzev5bbgk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yakp_xy-o"/><path class="f4hczz1_x"/><path class="ropq4jbek"/><path class="wzev5bbgk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:arrow-up-left-duotone" {...props}></Icon>
