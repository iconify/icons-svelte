<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zistk-b0s.css';
import '../../css/j/je0wawb_w.css';
import '../../css/p/pz_wm3b8b.css';
import '../../css/f/fcwlc9ihp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zistk-b0s"/><path class="zistk-b0s"/><path class="je0wawb_w"/><path class="pz_wm3b8b"/><path class="fcwlc9ihp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:message-square-more-duotone" {...props}></Icon>
