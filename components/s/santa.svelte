<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gizpjcqnv.css';
import '../../css/l/lhaalbbgl.css';
import '../../css/u/ueiqnsh5x.css';
import '../../css/q/qddbmobok.css';
import '../../css/k/kk4ry0agr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gizpjcqnv"/><circle class="lhaalbbgl"/><rect class="ueiqnsh5x"/><path class="qddbmobok"/><path class="kk4ry0agr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:santa" {...props}></Icon>
