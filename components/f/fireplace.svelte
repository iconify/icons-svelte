<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/netzyftyo.css';
import '../../css/z/ze_2o-vxp.css';
import '../../css/l/laumppkbd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="netzyftyo"/><path class="ze_2o-vxp"/><path class="laumppkbd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:fireplace" {...props}></Icon>
