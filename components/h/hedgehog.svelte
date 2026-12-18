<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u_je8fmlv.css';
import '../../css/v/vxh9rxhki.css';
import '../../css/x/xanpn3b0p.css';
import '../../css/s/sey93sbvr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u_je8fmlv"/><path class="vxh9rxhki"/><circle class="xanpn3b0p"/><path class="sey93sbvr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hedgehog" {...props}></Icon>
