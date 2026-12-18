<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h3lqqcckl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h3lqqcckl"/><line x1="12" x2="12" y1="2.75" y2="5"/><line x1="9.5" x2="14.5" y1="2.75" y2="2.75"/><line x1="7" x2="17" y1="13" y2="13"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:gas-cylinder" {...props}></Icon>
