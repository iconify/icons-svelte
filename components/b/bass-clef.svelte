<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lu0oiccpb.css';
import '../../css/g/g_7acsbha.css';
import '../../css/n/n_dhjnb2g.css';
import '../../css/n/namedcckn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lu0oiccpb"/><circle class="g_7acsbha"/><circle class="n_dhjnb2g"/><circle class="namedcckn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bass-clef" {...props}></Icon>
