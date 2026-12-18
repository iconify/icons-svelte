<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/j78w0m21j.css';
import '../../css/x/xql02dbds.css';
import '../../css/t/tm2jjrbfq.css';
import '../../css/s/s9d8c4bsj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="j78w0m21j"/><path class="xql02dbds"/><circle class="tm2jjrbfq"/><path class="s9d8c4bsj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:swatches-plus" {...props}></Icon>
