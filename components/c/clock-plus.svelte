<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/ttreygbsg.css';
import '../../css/v/vakh37eby.css';
import '../../css/c/c3wgojkty.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ttreygbsg"/><path class="vakh37eby wm-a"/><path class="c3wgojkty wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:clock-plus" {...props}></Icon>
