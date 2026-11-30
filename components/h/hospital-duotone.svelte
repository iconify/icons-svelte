<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/u0_d6sbrj.css';
import '../../css/h/hgjyjobhk.css';
import '../../css/r/r1f1s9nql.css';
import '../../css/m/m9fue2b8h.css';
import '../../css/b/bs7qipb-w.css';
import '../../css/i/iosag-ytp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="u0_d6sbrj"/><path class="hgjyjobhk"/><path class="r1f1s9nql"/><path class="m9fue2b8h"/><path class="bs7qipb-w"/><path class="iosag-ytp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hospital-duotone" {...props}></Icon>
