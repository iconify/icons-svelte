<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lmmfbo2mt.css';
import '../../css/t/t2qnvgbqi.css';
import '../../css/a/axrnp4b4f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="lmmfbo2mt"/><path class="t2qnvgbqi"/><path class="axrnp4b4f"/><path class="lmmfbo2mt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gallery-vertical-end-duotone" {...props}></Icon>
