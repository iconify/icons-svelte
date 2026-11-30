<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l1f8f8wpk.css';
import '../../css/d/dm9erwber.css';
import '../../css/f/f1gkwmk7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l1f8f8wpk"/><path class="dm9erwber"/><path class="f1gkwmk7u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:grid-2x2-x" {...props}></Icon>
