<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dl0xyubfp.css';
import '../../css/e/elrel4q7x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="20" x2="4" y1="7" y2="7"/><path class="dl0xyubfp"/><line x1="20" x2="4" y1="17" y2="17"/><path class="elrel4q7x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrows-left" {...props}></Icon>
