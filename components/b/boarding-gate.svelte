<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wbzlxybnr.css';
import '../../css/l/lbm2-fbii.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wbzlxybnr"/><line x1="2.75" x2="21.25" y1="21" y2="21"/><path class="lbm2-fbii"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:boarding-gate" {...props}></Icon>
