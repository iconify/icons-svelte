<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/z4kqd972s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z4kqd972s"/><line x1="8.5" x2="8.5" y1="19.5" y2="21"/><line x1="15.5" x2="15.5" y1="19.5" y2="21"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:suitcase-off" {...props}></Icon>
