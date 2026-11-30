<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mj5s13rae.css';
import '../../css/v/vi7bywbwq.css';
import '../../css/t/tnspednvf.css';
import '../../css/e/ex7g_1qkw.css';
import '../../css/c/cxjf4bc6z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mj5s13rae"/><path class="vi7bywbwq"/><path class="tnspednvf"/><path class="ex7g_1qkw"/><path class="cxjf4bc6z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:galaxy" {...props}></Icon>
