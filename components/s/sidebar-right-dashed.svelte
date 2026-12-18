<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><line x1="14.5" x2="14.5" y1="6.25" y2="8.25"/><line x1="14.5" x2="14.5" y1="11" y2="13"/><line x1="14.5" x2="14.5" y1="15.75" y2="17.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sidebar-right-dashed" {...props}></Icon>
