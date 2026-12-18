<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/r273opbnn.css';
import '../../css/i/iq7c02bsp.css';
import '../../css/x/xmwbxldlp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="r273opbnn"/><circle class="iq7c02bsp"/><path class="xmwbxldlp"/><line x1="12" x2="12" y1="16" y2="20.75"/><line x1="8.5" x2="15.5" y1="20.75" y2="20.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:fan" {...props}></Icon>
