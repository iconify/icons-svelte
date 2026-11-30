<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zwgl8fabc.css';
import '../../css/z/z-g8vslsa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zwgl8fabc"/><path class="zwgl8fabc"/><path class="z-g8vslsa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pine-tree-duotone" {...props}></Icon>
