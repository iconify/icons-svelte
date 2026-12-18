<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/ntcm-tldf.css';
import '../../css/v/vvqc633lt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ntcm-tldf"/><path class="vvqc633lt"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tax-off" {...props}></Icon>
