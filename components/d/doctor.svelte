<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/ckdeowbwc.css';
import '../../css/b/bjvrblnvk.css';
import '../../css/l/luw0g2kbt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ckdeowbwc"/><path class="bjvrblnvk"/><path class="luw0g2kbt"/><line x1="12" x2="12" y1="17" y2="21.25"/><line x1="16" x2="16" y1="16.25" y2="19.25"/><line x1="14.5" x2="17.5" y1="17.75" y2="17.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:doctor" {...props}></Icon>
