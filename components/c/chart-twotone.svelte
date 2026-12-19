<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qp9pfip5e.css';
import '../../css/s/slqszrbsp.css';
import '../../css/m/m19wn1bmk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qp9pfip5e"/><path class="slqszrbsp"/><path class="m19wn1bmk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:chart-twotone" {...props}></Icon>
