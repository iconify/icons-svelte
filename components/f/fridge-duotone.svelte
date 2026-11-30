<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/szn6mre7s.css';
import '../../css/h/h2omtfdxo.css';
import '../../css/o/ohgd3gv4d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="szn6mre7s"/><path class="szn6mre7s"/><path class="h2omtfdxo"/><path class="ohgd3gv4d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fridge-duotone" {...props}></Icon>
