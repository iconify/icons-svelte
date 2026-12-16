<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w2a296d2m.css';
import '../../css/o/oz2p_2bfl.css';
import '../../css/g/g_4pykb_t.css';
import '../../css/g/gzwijwbmv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w2a296d2m"/><path class="oz2p_2bfl wm-a"/><path class="g_4pykb_t"/><path class="gzwijwbmv wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:layout-panel-left-duo" {...props}></Icon>
