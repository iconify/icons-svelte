<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h4oaybclh.css';
import '../../css/n/nxb1qee-w.css';
import '../../css/p/p_n5j0y9e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h4oaybclh wm-k"/><path class="nxb1qee-w wm-k"/><path class="p_n5j0y9e wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:sun-snow-duo" {...props}></Icon>
