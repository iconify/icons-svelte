<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/n9j1s6x2o.css';
import '../../css/w/wx5z-acma.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="n9j1s6x2o"/><line x1="7.74" x2="16.26" y1="11" y2="11"/><path class="wx5z-acma"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:shuttlecock" {...props}></Icon>
