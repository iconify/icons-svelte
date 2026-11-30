<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wvbbq7zbp.css';
import '../../css/r/r9-8m60qe.css';
import '../../css/r/rhstsgbkl.css';
import '../../css/t/td9izue3p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wvbbq7zbp"/><path class="r9-8m60qe"/><path class="rhstsgbkl"/><path class="td9izue3p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mail-minus-duotone" {...props}></Icon>
