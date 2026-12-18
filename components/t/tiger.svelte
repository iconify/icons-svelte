<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tpqclbftg.css';
import '../../css/p/pou76_n-h.css';
import '../../css/d/drxqm4wok.css';
import '../../css/d/dq13v3w6c.css';
import '../../css/l/lsz0ozb0n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tpqclbftg"/><path class="pou76_n-h"/><circle class="drxqm4wok"/><circle class="dq13v3w6c"/><path class="lsz0ozb0n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tiger" {...props}></Icon>
