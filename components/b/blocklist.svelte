<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/r9bmh2vco.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="20.5" y1="5" y2="5"/><line x1="3.5" x2="11.5" y1="10.5" y2="10.5"/><line x1="3.5" x2="8.5" y1="16" y2="16"/><circle class="r9bmh2vco"/><line x1="13.32" x2="19.68" y1="12.82" y2="19.18"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:blocklist" {...props}></Icon>
