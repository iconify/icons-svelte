<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/z8jzrfblx.css';
import '../../css/b/buepte0yw.css';
import '../../css/k/kan8ebajo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="z8jzrfblx"/><path class="buepte0yw wm-a"/><path class="kan8ebajo wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:rose-bouquet" {...props}></Icon>
