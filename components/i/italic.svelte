<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="10" x2="19" y1="4.5" y2="4.5"/><line x1="5" x2="14" y1="19.5" y2="19.5"/><line x1="14.5" x2="9.5" y1="4.5" y2="19.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:italic" {...props}></Icon>
