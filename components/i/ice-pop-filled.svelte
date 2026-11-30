<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l_kkjcuyk.css';
import '../../css/n/nhb36kbgk.css';
import '../../css/f/fbu9arbzq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l_kkjcuyk"/><path class="nhb36kbgk"/><path class="fbu9arbzq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ice-pop-filled" {...props}></Icon>
