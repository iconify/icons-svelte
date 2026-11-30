<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/k-3ng_syv.css';
import '../../css/y/yb77oxbsr.css';
import '../../css/o/oryewxbge.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="k-3ng_syv"/><path class="yb77oxbsr"/><path class="oryewxbge"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:storm-duotone" {...props}></Icon>
