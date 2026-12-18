<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dau6xu-gm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dau6xu-gm"/><line x1="3" x2="21" y1="7.25" y2="7.25"/><line x1="3" x2="21" y1="10.75" y2="10.75"/><line x1="3" x2="21" y1="14.25" y2="14.25"/><line x1="16.5" x2="16.5" y1="14.25" y2="18"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:blinds" {...props}></Icon>
