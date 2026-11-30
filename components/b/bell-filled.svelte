<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tox13-tcb.css';
import '../../css/z/z8zplwbdy.css';
import '../../css/d/d-x0w88do.css';
import '../../css/g/gx48f1hwz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tox13-tcb"/><path class="z8zplwbdy"/><path class="d-x0w88do"/><path class="gx48f1hwz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bell-filled" {...props}></Icon>
