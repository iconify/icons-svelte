<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wlm0gvbck.css';
import '../../css/u/uit00vtdr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="4.5" y2="19.5"/><line x1="3" x2="8" y1="12" y2="12"/><path class="wlm0gvbck"/><line x1="21" x2="16" y1="12" y2="12"/><path class="uit00vtdr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrows-collapse-horizontal" {...props}></Icon>
