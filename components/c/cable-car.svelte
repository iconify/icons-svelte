<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tifebp-lz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="2.75" x2="21.25" y1="6.5" y2="3"/><line x1="12" x2="12" y1="4.75" y2="9"/><rect class="tifebp-lz"/><line x1="5.5" x2="18.5" y1="14" y2="14"/><line x1="12" x2="12" y1="9" y2="14"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cable-car" {...props}></Icon>
