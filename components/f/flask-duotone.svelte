<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w_42d8blt.css';
import '../../css/f/fv3ye0buw.css';
import '../../css/u/uub0p1naa.css';
import '../../css/t/tdkluy51h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w_42d8blt"/><path class="fv3ye0buw"/><path class="uub0p1naa"/><path class="tdkluy51h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:flask-duotone" {...props}></Icon>
