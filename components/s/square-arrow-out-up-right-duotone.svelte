<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/oyb-ncgiy.css';
import '../../css/e/ey45k9b5w.css';
import '../../css/f/fsc2y0boq.css';
import '../../css/q/qtj-xccdg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="oyb-ncgiy"/><path class="ey45k9b5w"/><path class="fsc2y0boq"/><path class="qtj-xccdg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-arrow-out-up-right-duotone" {...props}></Icon>
