<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><line x1="6.5" x2="17.5" y1="7.5" y2="7.5"/><line x1="6.5" x2="13.5" y1="11" y2="11"/><line x1="13" x2="18" y1="18" y2="13"/><line x1="16.75" x2="18.25" y1="18.25" y2="16.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:textarea" {...props}></Icon>
