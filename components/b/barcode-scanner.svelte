<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kko8gzbgq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kko8gzbgq"/><line x1="11.5" x2="11.5" y1="4" y2="10"/><line x1="6" x2="3" y1="5.5" y2="4"/><line x1="6" x2="3" y1="8.5" y2="10"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:barcode-scanner" {...props}></Icon>
