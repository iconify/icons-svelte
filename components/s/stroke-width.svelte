<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="20" y1="5" y2="5"/><line x1="4" x2="20" y1="10.25" y2="10.25"/><line x1="4" x2="20" y1="11" y2="11"/><line x1="4" x2="20" y1="16" y2="16"/><line x1="4" x2="20" y1="16.75" y2="16.75"/><line x1="4" x2="20" y1="17.5" y2="17.5"/><line x1="4" x2="20" y1="18.25" y2="18.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:stroke-width" {...props}></Icon>
