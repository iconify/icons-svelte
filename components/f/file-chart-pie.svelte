<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/j/j2nt178kg.css';
import '../../css/p/p3y5ophhm.css';
import '../../css/s/s73ylbbjz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="j2nt178kg"/><path class="p3y5ophhm"/><path class="s73ylbbjz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:file-chart-pie" {...props}></Icon>
