<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hglzv1puh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="21" y1="5" y2="5"/><line x1="3" x2="21" y1="19" y2="19"/><line x1="4.5" x2="19.5" y1="12" y2="12"/><path class="hglzv1puh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bandwidth" {...props}></Icon>
