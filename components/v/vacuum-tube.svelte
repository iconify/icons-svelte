<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/j_96r3bdo.css';
import '../../css/k/karfb-3jm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="j_96r3bdo"/><rect class="karfb-3jm"/><line x1="9.5" x2="9.5" y1="19.5" y2="21.25"/><line x1="14.5" x2="14.5" y1="19.5" y2="21.25"/><line x1="10" x2="10" y1="8.5" y2="13.5"/><line x1="14" x2="14" y1="8.5" y2="13.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:vacuum-tube" {...props}></Icon>
