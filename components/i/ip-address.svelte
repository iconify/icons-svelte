<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/d0f4gmpdb.css';
import '../../css/r/rdsyn-e6m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="d0f4gmpdb"/><line x1="9.25" x2="9.25" y1="7" y2="13"/><path class="rdsyn-e6m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ip-address" {...props}></Icon>
