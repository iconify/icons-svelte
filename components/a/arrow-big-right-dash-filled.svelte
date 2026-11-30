<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rkphr784r.css';
import '../../css/p/prd4y7vdr.css';
import '../../css/l/lbz2yq5no.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rkphr784r"/><path class="prd4y7vdr"/><path class="lbz2yq5no"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:arrow-big-right-dash-filled" {...props}></Icon>
