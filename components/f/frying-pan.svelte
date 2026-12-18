<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/at9vis2lk.css';
import '../../css/f/fou8_rbhl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="at9vis2lk"/><line x1="16.5" x2="21" y1="12.5" y2="12.5"/><path class="fou8_rbhl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:frying-pan" {...props}></Icon>
