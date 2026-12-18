<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dau6xu-gm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dau6xu-gm"/><line x1="6.25" x2="8.25" y1="6.5" y2="6.5"/><line x1="9" x2="9" y1="9" y2="17"/><line x1="15" x2="15" y1="9" y2="17"/><line x1="9" x2="15" y1="13" y2="13"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chemical-element" {...props}></Icon>
