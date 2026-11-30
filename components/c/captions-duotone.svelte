<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uj0k7jkdr.css';
import '../../css/j/j-hx2w-si.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="uj0k7jkdr"/><path class="uj0k7jkdr"/><path class="j-hx2w-si"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:captions-duotone" {...props}></Icon>
