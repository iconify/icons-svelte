<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/x29uuxblb.css';
import '../../css/q/qn62h1rce.css';
import '../../css/n/n-2tl8i7v.css';
import '../../css/l/lon40qbig.css';
import '../../css/d/d1zyr9bfc.css';
import '../../css/r/ranoiac5n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="x29uuxblb"/><path class="qn62h1rce"/><path class="n-2tl8i7v"/><path class="lon40qbig"/><path class="d1zyr9bfc"/><path class="ranoiac5n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:concierge-bell-filled" {...props}></Icon>
