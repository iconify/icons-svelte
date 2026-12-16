<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c-jxl690u.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/sg94m55cx.css';
import '../../css/g/g3b_g53zp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c-jxl690u secondary"/><g class="dt0cm9dhy primary"><path class="sg94m55cx"/><path class="g3b_g53zp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:crop-marks-duo" {...props}></Icon>
