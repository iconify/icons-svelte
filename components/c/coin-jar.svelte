<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mdcpemi9x.css';
import '../../css/q/qgtb45bno.css';
import '../../css/i/ide5axbrv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="mdcpemi9x"/><path class="qgtb45bno"/><circle class="ide5axbrv"/><line x1="12" x2="12" y1="13.75" y2="16.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:coin-jar" {...props}></Icon>
