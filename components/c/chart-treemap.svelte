<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dau6xu-gm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dau6xu-gm"/><line x1="11" x2="11" y1="3" y2="21"/><line x1="11" x2="21" y1="10.5" y2="10.5"/><line x1="16" x2="16" y1="10.5" y2="21"/><line x1="3" x2="11" y1="15" y2="15"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chart-treemap" {...props}></Icon>
