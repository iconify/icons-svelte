<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="6.5" x2="6.5" y1="7.5" y2="20.75"/><line x1="12" x2="12" y1="7.5" y2="20.75"/><line x1="17.5" x2="17.5" y1="7.5" y2="20.75"/><line x1="6.5" x2="10.5" y1="4.25" y2="4.25"/><line x1="13.5" x2="17.5" y1="4.25" y2="4.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cricket-stumps" {...props}></Icon>
