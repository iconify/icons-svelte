<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/t/txtbccv9q.css';
import '../../css/j/j0cg7en4i.css';
import '../../css/r/rajdm55ll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="txtbccv9q"/><path class="j0cg7en4i"/><path class="rajdm55ll"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:route-duotone" {...props}></Icon>
