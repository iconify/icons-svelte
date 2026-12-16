<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qmzdmrblv.css';
import '../../css/t/tvuastx4i.css';
import '../../css/n/nha_9bc7l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qmzdmrblv"/><path class="tvuastx4i wm-a"/><rect class="nha_9bc7l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:boxing-glove" {...props}></Icon>
