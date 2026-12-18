<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/ddd1lvb-z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ddd1lvb-z"/><line x1="7" x2="5.5" y1="15.75" y2="21"/><line x1="10.5" x2="9" y1="15.75" y2="21"/><line x1="14" x2="12.5" y1="15.75" y2="21"/><line x1="17.5" x2="16" y1="15.75" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cloud-downpour" {...props}></Icon>
