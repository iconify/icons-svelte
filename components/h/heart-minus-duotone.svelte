<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hih13abnk.css';
import '../../css/h/hdfbvmbdo.css';
import '../../css/t/t1h_jqbgm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hih13abnk"/><path class="hdfbvmbdo"/><path class="t1h_jqbgm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:heart-minus-duotone" {...props}></Icon>
