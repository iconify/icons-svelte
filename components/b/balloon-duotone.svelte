<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rupc0hv-a.css';
import '../../css/a/ax7dfccfy.css';
import '../../css/a/ao5zf8bxq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rupc0hv-a"/><path class="ax7dfccfy"/><path class="ao5zf8bxq"/><path class="rupc0hv-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:balloon-duotone" {...props}></Icon>
