<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xb0giubxc.css';
import '../../css/n/njjxklfjm.css';
import '../../css/x/xe4wxcctq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xb0giubxc"/><line x1="9" x2="20" y1="9.5" y2="7.5"/><circle class="njjxklfjm"/><circle class="xe4wxcctq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:music" {...props}></Icon>
