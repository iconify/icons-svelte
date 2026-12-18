<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vb0owj15o.css';
import '../../css/v/v73pmwv2r.css';
import '../../css/g/gk4wdpb6l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="vb0owj15o"/><rect class="v73pmwv2r"/><path class="gk4wdpb6l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ink-bottle" {...props}></Icon>
