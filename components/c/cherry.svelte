<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lhbuljbii.css';
import '../../css/b/bxhx4bb_c.css';
import '../../css/d/d74r-bzxf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="lhbuljbii"/><circle class="bxhx4bb_c"/><path class="d74r-bzxf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cherry" {...props}></Icon>
