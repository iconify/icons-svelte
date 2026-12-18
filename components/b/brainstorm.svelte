<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bbf9nq7ao.css';
import '../../css/e/eg6hjpd5l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bbf9nq7ao"/><line x1="10.5" x2="13.5" y1="20" y2="20"/><path class="eg6hjpd5l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:brainstorm" {...props}></Icon>
