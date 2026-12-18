<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/n1-z3xl5w.css';
import '../../css/g/gqivrr8lt.css';
import '../../css/w/wwe_d6-ii.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="n1-z3xl5w"/><circle class="gqivrr8lt"/><path class="wwe_d6-ii"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:rocket" {...props}></Icon>
