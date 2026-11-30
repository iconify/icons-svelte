<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/ev0y6652n.css';
import '../../css/c/cvefzxbis.css';
import '../../css/d/dndbn_m6y.css';
import '../../css/x/x_sizeyma.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ev0y6652n"/><path class="cvefzxbis"/><path class="dndbn_m6y"/><path class="x_sizeyma"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:corner-down-right-duotone" {...props}></Icon>
