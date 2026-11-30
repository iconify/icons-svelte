<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jqdq5bb6p.css';
import '../../css/f/fd3x0mbey.css';
import '../../css/p/p5h_vlb0m.css';
import '../../css/x/x8qfcsdsp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jqdq5bb6p"/><path class="fd3x0mbey"/><path class="p5h_vlb0m"/><path class="fd3x0mbey"/><path class="x8qfcsdsp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:files-duotone" {...props}></Icon>
