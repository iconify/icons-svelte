<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kz2x_s09r.css';
import '../../css/y/yhiyh9ahx.css';
import '../../css/v/v7cxl3zwh.css';
import '../../css/e/ehw9fwbut.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kz2x_s09r"/><path class="yhiyh9ahx"/><path class="v7cxl3zwh"/><path class="ehw9fwbut"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:scroll-blank-duotone" {...props}></Icon>
