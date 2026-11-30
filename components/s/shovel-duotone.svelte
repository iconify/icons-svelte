<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/c/cgon3r0xg.css';
import '../../css/y/yu5bbv23y.css';
import '../../css/a/aj4gd9b1e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="cgon3r0xg"/><path class="yu5bbv23y"/><path class="aj4gd9b1e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shovel-duotone" {...props}></Icon>
