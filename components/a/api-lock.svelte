<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rqcdhwbgp.css';
import '../../css/f/fw4id5u1n.css';
import '../../css/d/dz0zfxenq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rqcdhwbgp"/><line x1="3" x2="8.5" y1="12.75" y2="12.75"/><path class="fw4id5u1n"/><path class="dz0zfxenq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:api-lock" {...props}></Icon>
