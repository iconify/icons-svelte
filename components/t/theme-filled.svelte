<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mle56b92n.css';
import '../../css/p/p5_6ys37r.css';
import '../../css/l/lnnaaibla.css';
import '../../css/c/cgeuvabrs.css';
import '../../css/m/mrsltebjz.css';
import '../../css/a/az7ulrbzd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mle56b92n"/><path class="p5_6ys37r"/><path class="lnnaaibla"/><path class="cgeuvabrs"/><path class="mrsltebjz"/><path class="az7ulrbzd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:theme-filled" {...props}></Icon>
