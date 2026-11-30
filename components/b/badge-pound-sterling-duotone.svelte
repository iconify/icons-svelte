<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n8j4qgbdl.css';
import '../../css/p/pim7erfmu.css';
import '../../css/d/dzglhgbpk.css';
import '../../css/u/uimfufecn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n8j4qgbdl"/><path class="n8j4qgbdl"/><path class="pim7erfmu"/><path class="dzglhgbpk"/><path class="uimfufecn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:badge-pound-sterling-duotone" {...props}></Icon>
