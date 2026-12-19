<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/o/o1w6g_0wp.css';
import '../../css/a/a-r11cc1n.css';
import '../../css/z/z7-290bpq.css';
import '../../css/h/hy_7s5rsm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="o1w6g_0wp"/><path class="a-r11cc1n"/><path class="z7-290bpq"/><path class="hy_7s5rsm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:stellar-xlm-outline" {...props}></Icon>
