<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rqxhcbbmz.css';
import '../../css/e/eksvmw3lk.css';
import '../../css/r/r0t85no9f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rqxhcbbmz"/><path class="eksvmw3lk wm-a"/><path class="r0t85no9f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:person-walking-duo" {...props}></Icon>
