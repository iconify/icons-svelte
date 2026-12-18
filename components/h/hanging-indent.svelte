<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="20.5" y1="5" y2="5"/><line x1="9" x2="20.5" y1="10" y2="10"/><line x1="9" x2="20.5" y1="15" y2="15"/><line x1="9" x2="16" y1="20" y2="20"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hanging-indent" {...props}></Icon>
