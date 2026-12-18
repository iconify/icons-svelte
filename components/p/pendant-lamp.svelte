<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/we_xb182n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="2.75" y2="8"/><path class="we_xb182n"/><line x1="6.5" x2="5.5" y1="18.5" y2="20"/><line x1="17.5" x2="18.5" y1="18.5" y2="20"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pendant-lamp" {...props}></Icon>
