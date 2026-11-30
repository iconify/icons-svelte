<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xucbqc1sy.css';
import '../../css/w/wwg80xr7z.css';
import '../../css/e/e9mpo0bmd.css';
import '../../css/c/cxjf4bc6z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xucbqc1sy"/><path class="wwg80xr7z"/><path class="e9mpo0bmd"/><path class="cxjf4bc6z"/><path class="xucbqc1sy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:view-duotone" {...props}></Icon>
