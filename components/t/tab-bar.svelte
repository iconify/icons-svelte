<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';
import '../../css/q/qg12wcchd.css';
import '../../css/s/se-281b6h.css';
import '../../css/q/q2ir_rqmr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><line x1="3" x2="21" y1="13" y2="13"/><circle class="qg12wcchd"/><circle class="se-281b6h"/><circle class="q2ir_rqmr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tab-bar" {...props}></Icon>
