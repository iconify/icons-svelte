<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/uav2wwtrh.css';
import '../../css/n/ni_sx2buw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uav2wwtrh"/><line x1="11" x2="11" y1="7.5" y2="12"/><line x1="4.5" x2="4.5" y1="3" y2="11"/><path class="ni_sx2buw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hand-scroll" {...props}></Icon>
