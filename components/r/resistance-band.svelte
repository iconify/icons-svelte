<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o9c_dra9w.css';
import '../../css/k/kzlhtmbrv.css';
import '../../css/g/g8bz68bzl.css';
import '../../css/x/xudvfsb2p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o9c_dra9w"/><rect class="kzlhtmbrv"/><rect class="g8bz68bzl"/><path class="xudvfsb2p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:resistance-band" {...props}></Icon>
