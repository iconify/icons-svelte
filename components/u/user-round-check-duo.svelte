<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t7n_99bow.css';
import '../../css/f/f5cf9ixua.css';
import '../../css/o/ol60j4fmr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t7n_99bow"/><path class="f5cf9ixua wm-s"/><path class="ol60j4fmr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:user-round-check-duo" {...props}></Icon>
