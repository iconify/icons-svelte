<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/afspe5rkf.css';
import '../../css/q/q2-ugu5rd.css';
import '../../css/b/bm9i9kbrv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="afspe5rkf"/><circle class="q2-ugu5rd wm-s"/><circle class="bm9i9kbrv wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:cauldron" {...props}></Icon>
