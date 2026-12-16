<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mz52isg5o.css';
import '../../css/w/wbkrq8luj.css';
import '../../css/i/ijejc5g-y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mz52isg5o"/><path class="wbkrq8luj wm-a"/><path class="ijejc5g-y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:trumpet-duo" {...props}></Icon>
