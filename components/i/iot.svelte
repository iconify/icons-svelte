<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kf1fv0bzv.css';
import '../../css/q/qu_xg1bkk.css';
import '../../css/z/z4rpqorjy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="kf1fv0bzv"/><circle class="qu_xg1bkk"/><path class="z4rpqorjy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:iot" {...props}></Icon>
