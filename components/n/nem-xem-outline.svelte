<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/g-wdzxl3x.css';
import '../../css/v/v42zpuq6g.css';
import '../../css/v/vr3cakb4q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g-wdzxl3x"/><path class="v42zpuq6g"/><path class="vr3cakb4q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:nem-xem-outline" {...props}></Icon>
