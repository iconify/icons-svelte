<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e2b8gzbad.css';
import '../../css/h/h5gvr1b6p.css';
import '../../css/t/tvc7l19uz.css';
import '../../css/t/tnqvncb2o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e2b8gzbad"/><path class="h5gvr1b6p"/><path class="tvc7l19uz"/><path class="tnqvncb2o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:equal-approximately-duotone" {...props}></Icon>
