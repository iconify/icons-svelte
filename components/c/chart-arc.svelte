<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/ytgzcnb6k.css';
import '../../css/u/umt09ib0y.css';
import '../../css/d/dxlfp7byf.css';
import '../../css/n/nts7uubhh.css';
import '../../css/k/k162fybum.css';
import '../../css/s/sbmxrzbio.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ytgzcnb6k"/><path class="umt09ib0y"/><circle class="dxlfp7byf"/><circle class="nts7uubhh"/><circle class="k162fybum"/><circle class="sbmxrzbio"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chart-arc" {...props}></Icon>
