<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hqvze7bxl.css';
import '../../css/z/zli59_b5z.css';
import '../../css/s/shq1srnca.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hqvze7bxl"/><path class="zli59_b5z"/><path class="shq1srnca"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:eraser-duotone" {...props}></Icon>
