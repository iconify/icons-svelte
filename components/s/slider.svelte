<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f0bxknb4o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="7.5" y1="12" y2="12"/><circle class="f0bxknb4o"/><line x1="12.5" x2="20.5" y1="12" y2="12"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:slider" {...props}></Icon>
