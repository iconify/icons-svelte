<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/y_u7-5b9c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="y_u7-5b9c"/><line x1="3" x2="7" y1="9.5" y2="9.5"/><line x1="3" x2="7" y1="14.5" y2="14.5"/><line x1="17.5" x2="21" y1="12" y2="12"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:logic-gate" {...props}></Icon>
