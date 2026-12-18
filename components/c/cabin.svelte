<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sqmk3bcgm.css';
import '../../css/a/aq2p4sbip.css';
import '../../css/h/he943fwjp.css';
import '../../css/w/w8oc5dxpx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sqmk3bcgm"/><path class="aq2p4sbip"/><line x1="3.75" x2="20.25" y1="14" y2="14"/><line x1="3.75" x2="20.25" y1="17.5" y2="17.5"/><path class="he943fwjp"/><circle class="w8oc5dxpx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cabin" {...props}></Icon>
