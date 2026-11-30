<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nygjyxbhl.css';
import '../../css/n/nbdyt7bjh.css';
import '../../css/t/tack_ob7q.css';
import '../../css/f/fmma7fifq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nygjyxbhl"/><path class="nbdyt7bjh"/><path class="tack_ob7q"/><path class="fmma7fifq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:signpost-big" {...props}></Icon>
