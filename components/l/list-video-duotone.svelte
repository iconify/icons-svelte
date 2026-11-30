<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/t/t_l-p1bke.css';
import '../../css/k/k_vfb7aeb.css';
import '../../css/n/njonsjbwu.css';
import '../../css/f/fy4uq2box.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="t_l-p1bke"/><path class="k_vfb7aeb"/><path class="njonsjbwu"/><path class="fy4uq2box"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:list-video-duotone" {...props}></Icon>
