<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hbof9edgd.css';
import '../../css/d/dx4cwdvsn.css';
import '../../css/g/gas01mbse.css';
import '../../css/a/adc1ulbco.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="hbof9edgd"/><rect class="dx4cwdvsn"/><rect class="gas01mbse"/><path class="adc1ulbco"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:low-code" {...props}></Icon>
