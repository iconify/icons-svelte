<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cx-qsf3mc.css';
import '../../css/p/pvhis3buq.css';
import '../../css/c/cckpkbbne.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cx-qsf3mc"/><rect class="pvhis3buq"/><line x1="6.25" x2="6.25" y1="13" y2="15.25"/><circle class="cckpkbbne"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sewing-machine" {...props}></Icon>
