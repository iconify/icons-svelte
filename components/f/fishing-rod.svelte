<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rw8l0-byl.css';
import '../../css/s/sdzhm2ykb.css';
import '../../css/r/r-4u4cc8s.css';
import '../../css/w/w2s83wbbz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rw8l0-byl"/><circle class="sdzhm2ykb"/><path class="r-4u4cc8s"/><path class="w2s83wbbz wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:fishing-rod" {...props}></Icon>
