<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/yr1q2-bpm.css';
import '../../css/a/ap2ilbblh.css';
import '../../css/e/end9zsdfo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yr1q2-bpm"/><path class="ap2ilbblh"/><path class="end9zsdfo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:vibe-vibe-bulk" {...props}></Icon>
