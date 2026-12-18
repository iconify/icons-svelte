<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hcjlwt-zw.css';
import '../../css/l/l53hzacnr.css';
import '../../css/t/teo73my1q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hcjlwt-zw"/><circle class="l53hzacnr"/><path class="teo73my1q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:doll" {...props}></Icon>
