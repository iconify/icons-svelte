<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wjya8t25j.css';
import '../../css/u/uq1r5j99x.css';
import '../../css/p/pet64obeg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wjya8t25j"/><rect class="uq1r5j99x"/><line x1="7.5" x2="4.5" y1="14.5" y2="19.5"/><line x1="16.5" x2="19.5" y1="14.5" y2="19.5"/><line x1="3" x2="6" y1="19.5" y2="19.5"/><line x1="18" x2="21" y1="19.5" y2="19.5"/><path class="pet64obeg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:lunar-lander" {...props}></Icon>
