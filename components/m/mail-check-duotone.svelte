<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wvmm6dbmm.css';
import '../../css/m/mbz4duvjr.css';
import '../../css/r/rhstsgbkl.css';
import '../../css/q/ql9w4rbqj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wvmm6dbmm"/><path class="mbz4duvjr"/><path class="rhstsgbkl"/><path class="ql9w4rbqj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mail-check-duotone" {...props}></Icon>
