<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tqpszjnlt.css';
import '../../css/l/l8ndombhn.css';
import '../../css/y/yza3u6b3g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tqpszjnlt"/><rect class="l8ndombhn"/><path class="yza3u6b3g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:medical-record" {...props}></Icon>
