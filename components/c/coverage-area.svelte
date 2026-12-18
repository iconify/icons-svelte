<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o-hi97bwd.css';
import '../../css/g/g815fxa4m.css';
import '../../css/l/lsa2fbbpv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o-hi97bwd"/><circle class="g815fxa4m"/><path class="lsa2fbbpv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:coverage-area" {...props}></Icon>
