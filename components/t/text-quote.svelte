<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tifs31qnz.css';
import '../../css/u/u5c5o9bhk.css';
import '../../css/e/e20973bpd.css';
import '../../css/o/oqllb_brw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tifs31qnz"/><path class="u5c5o9bhk"/><path class="e20973bpd"/><path class="oqllb_brw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:text-quote" {...props}></Icon>
