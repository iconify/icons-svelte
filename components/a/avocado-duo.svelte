<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/sd24jtb6b.css';
import '../../css/m/mti16y02z.css';
import '../../css/w/w63kddbyp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="sd24jtb6b"/><path class="mti16y02z wm-a"/><path class="w63kddbyp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:avocado-duo" {...props}></Icon>
