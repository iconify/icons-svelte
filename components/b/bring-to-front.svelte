<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hs8escbzx.css';
import '../../css/e/e3g60ibwq.css';
import '../../css/z/z5drm6bpt.css';
import '../../css/o/oic7gacgk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hs8escbzx"/><path class="e3g60ibwq"/><rect class="z5drm6bpt"/><line x1="16.5" x2="16.5" y1="9.75" y2="5.25"/><path class="oic7gacgk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bring-to-front" {...props}></Icon>
