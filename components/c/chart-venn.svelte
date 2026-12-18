<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sl6ergl1b.css';
import '../../css/h/hs3yljbrb.css';
import '../../css/q/qy4_2lb3o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="sl6ergl1b"/><circle class="hs3yljbrb"/><circle class="qy4_2lb3o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chart-venn" {...props}></Icon>
