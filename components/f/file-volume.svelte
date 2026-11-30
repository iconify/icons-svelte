<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/milvkg3cv.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/k/k1oyc_1rf.css';
import '../../css/r/rwmabpb2v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="milvkg3cv"/><path class="boz1ay-3b"/><path class="k1oyc_1rf"/><path class="rwmabpb2v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:file-volume" {...props}></Icon>
