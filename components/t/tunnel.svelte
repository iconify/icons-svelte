<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tfsn1l0mu.css';
import '../../css/w/woq4hepxe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tfsn1l0mu"/><path class="woq4hepxe"/><line x1="12" x2="12" y1="17.5" y2="21"/><line x1="2.75" x2="7" y1="21" y2="21"/><line x1="17" x2="21.25" y1="21" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tunnel" {...props}></Icon>
