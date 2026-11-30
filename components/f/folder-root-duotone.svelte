<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kdhzq9elx.css';
import '../../css/w/wkmt2ih6e.css';
import '../../css/x/xyf3o9drf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kdhzq9elx"/><path class="kdhzq9elx"/><path class="wkmt2ih6e"/><path class="xyf3o9drf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder-root-duotone" {...props}></Icon>
