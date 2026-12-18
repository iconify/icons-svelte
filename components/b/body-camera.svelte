<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/ddq1uipss.css';
import '../../css/t/th6c18bzv.css';
import '../../css/g/gmadaybic.css';
import '../../css/s/se-281b6h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ddq1uipss"/><circle class="th6c18bzv"/><rect class="gmadaybic"/><circle class="se-281b6h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:body-camera" {...props}></Icon>
