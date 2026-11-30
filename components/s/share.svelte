<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zpzcqdqhp.css';
import '../../css/h/h0olanbwb.css';
import '../../css/v/vy2fgy-hu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zpzcqdqhp"/><path class="h0olanbwb"/><path class="vy2fgy-hu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:share" {...props}></Icon>
