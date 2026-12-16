<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f657_9nyi.css';
import '../../css/l/lg-8n1num.css';
import '../../css/m/m-x-o-bft.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="f657_9nyi"/><path class="lg-8n1num"/><path class="m-x-o-bft wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:kanban-duo" {...props}></Icon>
