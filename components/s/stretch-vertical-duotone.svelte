<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kwxigrrhn.css';
import '../../css/t/t80m7ybvg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kwxigrrhn"/><path class="t80m7ybvg"/><path class="kwxigrrhn"/><path class="t80m7ybvg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:stretch-vertical-duotone" {...props}></Icon>
