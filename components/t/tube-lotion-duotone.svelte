<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f0ml36fde.css';
import '../../css/j/jihkmta3c.css';
import '../../css/q/qtr4db1jn.css';
import '../../css/e/e1jy21bsg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="f0ml36fde"/><path class="jihkmta3c"/><path class="qtr4db1jn"/><path class="jihkmta3c"/><path class="e1jy21bsg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:tube-lotion-duotone" {...props}></Icon>
