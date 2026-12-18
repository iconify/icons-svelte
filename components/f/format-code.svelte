<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jazijkb-h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="15" y1="5" y2="5"/><line x1="7.5" x2="18" y1="9.5" y2="9.5"/><line x1="7.5" x2="11.5" y1="14" y2="14"/><line x1="3.5" x2="10" y1="18.5" y2="18.5"/><path class="jazijkb-h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:format-code" {...props}></Icon>
