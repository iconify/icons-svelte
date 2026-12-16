<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/iuq563b-u.css';
import '../../css/m/myxa89bvk.css';
import '../../css/r/r52jolbzm.css';
import '../../css/m/mjyyd3bce.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="iuq563b-u wm-k"/><path class="myxa89bvk wm-a"/><path class="r52jolbzm wm-k"/><circle class="mjyyd3bce wm-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:vacuum-duo" {...props}></Icon>
