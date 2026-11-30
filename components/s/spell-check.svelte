<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/s0oy4llbk.css';
import '../../css/q/qq4xsqo4l.css';
import '../../css/y/ydinxmf-y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="s0oy4llbk"/><path class="qq4xsqo4l"/><path class="ydinxmf-y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:spell-check" {...props}></Icon>
