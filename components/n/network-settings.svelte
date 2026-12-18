<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rxyste3cf.css';
import '../../css/w/wd4nwzh_q.css';
import '../../css/x/xtekmibey.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rxyste3cf"/><rect class="wd4nwzh_q"/><line x1="12" x2="12" y1="8" y2="12"/><path class="xtekmibey"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:network-settings" {...props}></Icon>
