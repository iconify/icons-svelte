<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/r_rkxyb0i.css';
import '../../css/o/obu2n0b9q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r_rkxyb0i"/><line x1="12" x2="12" y1="13" y2="9.5"/><path class="obu2n0b9q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:investment" {...props}></Icon>
