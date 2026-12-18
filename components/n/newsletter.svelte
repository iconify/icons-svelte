<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pg5nzgxkb.css';
import '../../css/p/p94borhsd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="pg5nzgxkb"/><rect class="p94borhsd"/><line x1="14" x2="17" y1="7" y2="7"/><line x1="14" x2="17" y1="10.5" y2="10.5"/><line x1="6.5" x2="17" y1="14" y2="14"/><line x1="6.5" x2="13" y1="17.5" y2="17.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:newsletter" {...props}></Icon>
