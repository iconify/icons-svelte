<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nmlbl3b2b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="3.5" y1="5" y2="19"/><line x1="11.5" x2="11.5" y1="5" y2="19"/><line x1="3.5" x2="11.5" y1="12" y2="12"/><path class="nmlbl3b2b"/><line x1="18.75" x2="18.75" y1="12.75" y2="19"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:heading-4" {...props}></Icon>
