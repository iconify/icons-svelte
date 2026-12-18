<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bhmgxdbrq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="4" y1="4" y2="20"/><path class="bhmgxdbrq"/><line x1="8.5" x2="20" y1="14" y2="14"/><line x1="8.5" x2="16" y1="19" y2="19"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:blockquote" {...props}></Icon>
