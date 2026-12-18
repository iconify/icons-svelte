<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lu-66ebzq.css';
import '../../css/n/njjxklfjm.css';
import '../../css/y/ytrq-3b1n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lu-66ebzq"/><circle class="njjxklfjm"/><path class="ytrq-3b1n"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:music-off" {...props}></Icon>
