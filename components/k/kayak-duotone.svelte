<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tj-gxvbnz.css';
import '../../css/k/kmu3imdzh.css';
import '../../css/v/v-yh1jesg.css';
import '../../css/w/wthp1nbxj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tj-gxvbnz"/><path class="kmu3imdzh"/><path class="tj-gxvbnz"/><path class="v-yh1jesg"/><path class="wthp1nbxj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:kayak-duotone" {...props}></Icon>
