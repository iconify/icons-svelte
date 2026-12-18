<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/g_0eihbwc.css';
import '../../css/j/jmxpclb3m.css';
import '../../css/h/hj0yuccvk.css';
import '../../css/k/k0smctd-d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g_0eihbwc"/><circle class="jmxpclb3m"/><circle class="hj0yuccvk"/><circle class="k0smctd-d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cloud-snow" {...props}></Icon>
