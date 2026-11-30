<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w40t9b6gy.css';
import '../../css/t/tvth8cdaz.css';
import '../../css/h/hctgzi56e.css';
import '../../css/a/ah22z-bzy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w40t9b6gy"/><path class="tvth8cdaz"/><path class="w40t9b6gy"/><path class="hctgzi56e"/><path class="ah22z-bzy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:drive-duotone" {...props}></Icon>
