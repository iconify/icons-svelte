<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tprycrzwd.css';
import '../../css/x/xv-lyl1mf.css';
import '../../css/t/td-w4-bli.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tprycrzwd"/><path class="xv-lyl1mf"/><path class="td-w4-bli"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:step-back-filled" {...props}></Icon>
