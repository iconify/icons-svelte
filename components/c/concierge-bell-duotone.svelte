<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nrbt3g_xu.css';
import '../../css/n/n-2tl8i7v.css';
import '../../css/l/lon40qbig.css';
import '../../css/d/d1zyr9bfc.css';
import '../../css/r/ranoiac5n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nrbt3g_xu"/><path class="n-2tl8i7v"/><path class="n-2tl8i7v"/><path class="lon40qbig"/><path class="d1zyr9bfc"/><path class="ranoiac5n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:concierge-bell-duotone" {...props}></Icon>
