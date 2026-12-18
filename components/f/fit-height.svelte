<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u4beqhuef.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="7.5" y2="16.5"/><path class="u4beqhuef"/><line x1="4" x2="20" y1="4" y2="4"/><line x1="4" x2="20" y1="20" y2="20"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:fit-height" {...props}></Icon>
