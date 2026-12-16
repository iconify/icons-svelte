<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h77l56x-o.css';
import '../../css/s/sth58obfu.css';
import '../../css/l/lqrvfdczb.css';
import '../../css/d/dgfiv57yg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h77l56x-o"/><path class="sth58obfu"/><path class="lqrvfdczb wm-a"/><path class="dgfiv57yg wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:sky-lantern-duo" {...props}></Icon>
