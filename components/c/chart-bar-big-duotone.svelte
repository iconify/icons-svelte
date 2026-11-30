<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/v/vajax-0mf.css';
import '../../css/k/k8-kke3lt.css';
import '../../css/l/l8jgbobnz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="vajax-0mf"/><path class="k8-kke3lt"/><path class="l8jgbobnz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chart-bar-big-duotone" {...props}></Icon>
