<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/k/kkmgl3b2d.css';
import '../../css/f/f7299m29s.css';
import '../../css/s/s7z5qybuj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="kkmgl3b2d"/><path class="f7299m29s"/><path class="s7z5qybuj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:vegan-duotone" {...props}></Icon>
