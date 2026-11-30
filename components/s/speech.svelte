<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cn3jfg8bs.css';
import '../../css/d/dnkxjgcjz.css';
import '../../css/k/kp8wq3b8t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="cn3jfg8bs"/><path class="dnkxjgcjz"/><path class="kp8wq3b8t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:speech" {...props}></Icon>
