<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cidv6kboi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="cidv6kboi"/><line x1="4" x2="20" y1="8" y2="8"/><line x1="4" x2="20" y1="14" y2="14"/><line x1="7.5" x2="13.5" y1="11" y2="11"/><line x1="7.5" x2="15.5" y1="17.5" y2="17.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:symbol-class" {...props}></Icon>
