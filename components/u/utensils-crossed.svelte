<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/q_amueb4c.css';
import '../../css/x/xla_on4cz.css';
import '../../css/c/cxo3dxbic.css';
import '../../css/s/s_o1vuatk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="q_amueb4c"/><path class="xla_on4cz"/><path class="cxo3dxbic"/><path class="s_o1vuatk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:utensils-crossed" {...props}></Icon>
