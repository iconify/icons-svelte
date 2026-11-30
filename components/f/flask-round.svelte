<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/p0mxnlb6e.css';
import '../../css/x/xmopbdc-t.css';
import '../../css/t/tdkluy51h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="p0mxnlb6e"/><path class="xmopbdc-t"/><path class="tdkluy51h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:flask-round" {...props}></Icon>
