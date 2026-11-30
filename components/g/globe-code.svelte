<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vxn7ohb5z.css';
import '../../css/l/lasdtybzg.css';
import '../../css/l/l2cottbay.css';
import '../../css/y/yv4uhyixz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vxn7ohb5z"/><path class="lasdtybzg"/><path class="l2cottbay"/><path class="yv4uhyixz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:globe-code" {...props}></Icon>
