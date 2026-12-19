<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/in1dviszv.css';
import '../../css/p/pw_de1b7i.css';
import '../../css/a/amz3b78zm.css';
import '../../css/d/dgs6n3beq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="in1dviszv"><path class="pw_de1b7i"/><path class="amz3b78zm"/><path class="dgs6n3beq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:be-twotone" {...props}></Icon>
