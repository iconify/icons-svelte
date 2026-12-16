<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yupv2wbov.css';
import '../../css/q/qr4ochb5c.css';
import '../../css/r/rlxe79bbc.css';
import '../../css/j/jm-o6kx0w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yupv2wbov"/><path class="qr4ochb5c wm-s"/><path class="rlxe79bbc"/><path class="jm-o6kx0w wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:pencil-off-duo" {...props}></Icon>
