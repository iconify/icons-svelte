<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zc3p76bic.css';
import '../../css/x/xsyy2mbco.css';
import '../../css/t/tnmk610vr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zc3p76bic"/><path class="xsyy2mbco"/><path class="zc3p76bic"/><path class="xsyy2mbco"/><path class="tnmk610vr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:align-start-horizontal-duotone" {...props}></Icon>
