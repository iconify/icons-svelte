<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bguol5b9d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4.5" x2="4.5" y1="4" y2="20"/><line x1="9.5" x2="9.5" y1="4" y2="15.5"/><path class="bguol5b9d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:barcode-search" {...props}></Icon>
