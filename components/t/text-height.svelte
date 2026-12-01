<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l8uj6_bcy.css';
import '../../css/n/nj4trvbzr.css';
import '../../css/n/n9os_vbee.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l8uj6_bcy"/><path class="nj4trvbzr"/><path class="n9os_vbee"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:text-height" {...props}></Icon>
