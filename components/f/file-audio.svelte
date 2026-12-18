<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/r-rt0smax.css';
import '../../css/l/lcgbj077i.css';
import '../../css/i/ie38d_bqd.css';
import '../../css/z/zhp4mxb7s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r-rt0smax"/><path class="lcgbj077i"/><circle class="ie38d_bqd"/><path class="zhp4mxb7s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:file-audio" {...props}></Icon>
