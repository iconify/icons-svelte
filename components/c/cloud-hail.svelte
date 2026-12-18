<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/g_0eihbwc.css';
import '../../css/k/kjsokvbpl.css';
import '../../css/e/e32n0zb3l.css';
import '../../css/h/hta5h2bdl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g_0eihbwc"/><circle class="kjsokvbpl"/><circle class="e32n0zb3l"/><circle class="hta5h2bdl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cloud-hail" {...props}></Icon>
