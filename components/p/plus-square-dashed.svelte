<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/ciaq1zogv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ciaq1zogv"/><line x1="10.5" x2="13.5" y1="3" y2="3"/><line x1="21" x2="21" y1="10.5" y2="13.5"/><line x1="10.5" x2="13.5" y1="21" y2="21"/><line x1="3" x2="3" y1="10.5" y2="13.5"/><line x1="12" x2="12" y1="8" y2="16"/><line x1="8" x2="16" y1="12" y2="12"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:plus-square-dashed" {...props}></Icon>
