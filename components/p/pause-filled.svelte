<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bq661hb2l.css';
import '../../css/i/izpz64b6w.css';
import '../../css/l/l6b_ssblp.css';
import '../../css/j/j7ic502mq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="bq661hb2l"/><path class="izpz64b6w"/><path class="l6b_ssblp"/><path class="j7ic502mq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pause-filled" {...props}></Icon>
