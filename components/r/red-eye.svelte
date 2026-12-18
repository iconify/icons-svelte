<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/p8ax-vapv.css';
import '../../css/g/gv72q41jc.css';
import '../../css/v/vr0qxbbvf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p8ax-vapv"/><circle class="gv72q41jc"/><path class="vr0qxbbvf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:red-eye" {...props}></Icon>
