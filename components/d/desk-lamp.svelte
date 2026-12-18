<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/ng85-vb_x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4.5" x2="12.5" y1="21" y2="21"/><line x1="8.5" x2="6" y1="21" y2="13"/><line x1="6" x2="12" y1="13" y2="7"/><path class="ng85-vb_x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:desk-lamp" {...props}></Icon>
