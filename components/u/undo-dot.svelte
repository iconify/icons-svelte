<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lxx9n6h1a.css';
import '../../css/x/xr-tb39_u.css';
import '../../css/x/xriyyfb-n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lxx9n6h1a"/><path class="xr-tb39_u"/><circle class="xriyyfb-n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:undo-dot" {...props}></Icon>
