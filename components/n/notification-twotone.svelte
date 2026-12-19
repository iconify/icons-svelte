<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/in1dviszv.css';
import '../../css/j/jy340_b8w.css';
import '../../css/t/trxxz0bto.css';
import '../../css/p/pdb40fbeb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="in1dviszv"><path class="jy340_b8w"/><path class="trxxz0bto"/><path class="pdb40fbeb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:notification-twotone" {...props}></Icon>
