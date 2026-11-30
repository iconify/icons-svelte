<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m-94gpuqv.css';
import '../../css/e/e14kgybxc.css';
import '../../css/y/y_gubef4h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m-94gpuqv"/><path class="e14kgybxc"/><path class="y_gubef4h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ear-duotone" {...props}></Icon>
