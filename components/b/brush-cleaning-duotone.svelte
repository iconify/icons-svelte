<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/igry1hp8g.css';
import '../../css/d/dv2_6evyg.css';
import '../../css/t/tb1zwba-n.css';
import '../../css/z/z9aydpbtk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="igry1hp8g"/><path class="dv2_6evyg"/><path class="tb1zwba-n"/><path class="igry1hp8g"/><path class="z9aydpbtk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:brush-cleaning-duotone" {...props}></Icon>
