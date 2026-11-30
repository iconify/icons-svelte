<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l72wyycbo.css';
import '../../css/d/d_v-mrbqn.css';
import '../../css/x/x58s1bozc.css';
import '../../css/u/uadefenvd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l72wyycbo"/><path class="d_v-mrbqn"/><path class="x58s1bozc"/><path class="uadefenvd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:martini-filled" {...props}></Icon>
