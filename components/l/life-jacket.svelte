<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/to0qb-6dr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="to0qb-6dr"/><line x1="12" x2="12" y1="8" y2="21"/><line x1="4.5" x2="19.5" y1="13" y2="13"/><line x1="4.5" x2="19.5" y1="17" y2="17"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:life-jacket" {...props}></Icon>
