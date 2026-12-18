<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dwzlq91rt.css';
import '../../css/j/jhgk0ib4y.css';
import '../../css/p/p7e3-qx4n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dwzlq91rt"/><circle class="jhgk0ib4y"/><path class="p7e3-qx4n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:geofence-alert" {...props}></Icon>
