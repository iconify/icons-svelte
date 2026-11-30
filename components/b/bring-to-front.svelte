<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wetoe6pcg.css';
import '../../css/u/ul4rshbth.css';
import '../../css/p/pc_oi3nvv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wetoe6pcg"/><path class="ul4rshbth"/><path class="pc_oi3nvv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bring-to-front" {...props}></Icon>
