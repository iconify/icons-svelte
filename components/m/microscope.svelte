<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lz_rr3bry.css';
import '../../css/x/xs98nzbgq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lz_rr3bry"/><path class="xs98nzbgq"/><line x1="6" x2="17.47" y1="15.5" y2="15.5"/><line x1="4.5" x2="19.5" y1="20.5" y2="20.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:microscope" {...props}></Icon>
