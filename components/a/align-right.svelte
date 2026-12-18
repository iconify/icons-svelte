<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="20" y1="6" y2="6"/><line x1="10" x2="20" y1="10" y2="10"/><line x1="4" x2="20" y1="14" y2="14"/><line x1="10" x2="20" y1="18" y2="18"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:align-right" {...props}></Icon>
