<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fb7c6pbnp.css';
import '../../css/z/zjxaje74m.css';
import '../../css/r/rltcwwbsd.css';
import '../../css/d/dse53k6rb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fb7c6pbnp"/><path class="zjxaje74m"/><path class="rltcwwbsd"/><path class="dse53k6rb"/><path class="fb7c6pbnp"/><path class="zjxaje74m"/><path class="rltcwwbsd"/><path class="dse53k6rb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:component-duotone" {...props}></Icon>
