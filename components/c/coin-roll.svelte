<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/ae9xghfqa.css';
import '../../css/i/ifo9y3bwt.css';
import '../../css/y/y39qks2dx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ae9xghfqa"/><path class="ifo9y3bwt"/><path class="y39qks2dx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:coin-roll" {...props}></Icon>
