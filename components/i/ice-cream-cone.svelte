<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/ab4-5elic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ab4-5elic"/><line x1="9.5" x2="14.63" y1="11" y2="16"/><line x1="14.5" x2="9.38" y1="11" y2="16"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ice-cream-cone" {...props}></Icon>
