<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/veg8j1byi.css';
import '../../css/i/i_isr854p.css';
import '../../css/d/d-r-ufb-w.css';
import '../../css/b/b1-ok5bzt.css';
import '../../css/g/g1b3l2bfw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="veg8j1byi"/><path class="i_isr854p wm-a"/><path class="d-r-ufb-w wm-s"/><path class="b1-ok5bzt"/><path class="g1b3l2bfw wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hospital-bed-duo" {...props}></Icon>
