<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="10" x2="10" y1="5.5" y2="18.5"/><line x1="14" x2="14" y1="5.5" y2="18.5"/><line x1="3" x2="10" y1="12" y2="12"/><line x1="14" x2="21" y1="12" y2="12"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:capacitor" {...props}></Icon>
