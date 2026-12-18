<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/x/xmzg1j3dc.css';
import '../../css/o/oqrcvpbly.css';
import '../../css/z/ziux8lrgt.css';
import '../../css/r/r3vvj2bul.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="xmzg1j3dc"/><path class="oqrcvpbly"/><path class="ziux8lrgt"/><path class="r3vvj2bul"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:bell-minus" {...props}></Icon>
