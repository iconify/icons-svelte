<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t29xu2b_r.css';
import '../../css/y/yx4rg5bvr.css';
import '../../css/h/h2-2dgnfu.css';
import '../../css/a/aj9e8upiv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t29xu2b_r"/><path class="yx4rg5bvr"/><path class="h2-2dgnfu"/><path class="aj9e8upiv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dollar-duotone" {...props}></Icon>
