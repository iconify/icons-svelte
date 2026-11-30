<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/so7639bqv.css';
import '../../css/r/r28mj8bsf.css';
import '../../css/g/g0tjllbol.css';
import '../../css/m/mf4u37b3u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="so7639bqv"/><path class="r28mj8bsf"/><path class="g0tjllbol"/><path class="mf4u37b3u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-arrow-up-exit-duotone" {...props}></Icon>
