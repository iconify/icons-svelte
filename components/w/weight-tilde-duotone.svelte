<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rl_p2s3kc.css';
import '../../css/c/cg23_2b5x.css';
import '../../css/p/pkbag3bdl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rl_p2s3kc"/><path class="cg23_2b5x"/><path class="rl_p2s3kc"/><path class="pkbag3bdl"/><path class="cg23_2b5x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:weight-tilde-duotone" {...props}></Icon>
