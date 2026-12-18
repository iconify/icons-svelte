<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/p_o5tndbi.css';
import '../../css/m/mz9k5829f.css';
import '../../css/n/nf-9ffrfu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p_o5tndbi"/><rect class="mz9k5829f"/><path class="nf-9ffrfu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:olive-oil" {...props}></Icon>
