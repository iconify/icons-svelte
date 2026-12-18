<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="12.5" y2="21"/><line x1="12" x2="6.5" y1="12.5" y2="5"/><line x1="12" x2="17.5" y1="12.5" y2="5"/><line x1="7.5" x2="3.75" y1="12" y2="7"/><line x1="16.5" x2="20.25" y1="12" y2="7"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:antibody" {...props}></Icon>
