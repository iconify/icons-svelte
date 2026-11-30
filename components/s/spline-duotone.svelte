<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/l/le55sybqk.css';
import '../../css/o/odu51tbkx.css';
import '../../css/n/nrw1tbcax.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="le55sybqk"/><path class="odu51tbkx"/><path class="nrw1tbcax"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:spline-duotone" {...props}></Icon>
