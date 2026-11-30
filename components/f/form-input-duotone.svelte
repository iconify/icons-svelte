<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/z2cu1n7fz.css';
import '../../css/x/x9ahn40kq.css';
import '../../css/i/ivr-l3qlq.css';
import '../../css/k/kj59tk9ud.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="z2cu1n7fz"/><path class="z2cu1n7fz"/><path class="x9ahn40kq"/><path class="ivr-l3qlq"/><path class="kj59tk9ud"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:form-input-duotone" {...props}></Icon>
