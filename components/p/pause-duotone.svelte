<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/izpz64b6w.css';
import '../../css/j/j7ic502mq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="izpz64b6w"/><path class="j7ic502mq"/><path class="izpz64b6w"/><path class="j7ic502mq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pause-duotone" {...props}></Icon>
