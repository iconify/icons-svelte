<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wjht0sbqi.css';
import '../../css/q/q7itf0b-c.css';
import '../../css/q/q5_3b4dzk.css';
import '../../css/c/cn3jfg8bs.css';
import '../../css/d/dnkxjgcjz.css';
import '../../css/k/kp8wq3b8t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wjht0sbqi"/><path class="q7itf0b-c"/><path class="q5_3b4dzk"/><path class="cn3jfg8bs"/><path class="dnkxjgcjz"/><path class="kp8wq3b8t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:speech-duotone" {...props}></Icon>
