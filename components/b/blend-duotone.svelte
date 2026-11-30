<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pg48ylb9x.css';
import '../../css/i/i13zg6b-d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pg48ylb9x"/><path class="i13zg6b-d"/><path class="pg48ylb9x"/><path class="i13zg6b-d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:blend-duotone" {...props}></Icon>
