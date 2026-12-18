<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/z2mx0qbqn.css';
import '../../css/l/l4jcr1bdv.css';
import '../../css/r/rko-1-18p.css';
import '../../css/w/w02qmxbvv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="z2mx0qbqn"/><circle class="l4jcr1bdv"/><circle class="rko-1-18p"/><circle class="w02qmxbvv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:soap-bar" {...props}></Icon>
