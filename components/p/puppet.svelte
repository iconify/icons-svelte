<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rpgoq2q0t.css';
import '../../css/d/dxt4vubhn.css';
import '../../css/o/oe7_p91vm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="5.5" x2="18.5" y1="4" y2="4"/><path class="rpgoq2q0t"/><circle class="dxt4vubhn"/><path class="oe7_p91vm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:puppet" {...props}></Icon>
