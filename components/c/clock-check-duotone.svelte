<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dcv0llb9o.css';
import '../../css/h/hwcs2oboj.css';
import '../../css/i/iddrhtujz.css';
import '../../css/q/ql9w4rbqj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dcv0llb9o"/><path class="hwcs2oboj"/><path class="iddrhtujz"/><path class="ql9w4rbqj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:clock-check-duotone" {...props}></Icon>
