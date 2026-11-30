<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vkg6wz7io.css';
import '../../css/j/jy50pbp7z.css';
import '../../css/g/gkax-vi4z.css';
import '../../css/v/vbd-33-vf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vkg6wz7io"/><path class="jy50pbp7z"/><path class="gkax-vi4z"/><path class="vbd-33-vf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:enter-fullscreen" {...props}></Icon>
