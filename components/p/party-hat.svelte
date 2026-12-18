<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/ce0e_ibdf.css';
import '../../css/i/ikirqmbyo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ce0e_ibdf"/><circle class="ikirqmbyo"/><line x1="9" x2="14" y1="12" y2="10"/><line x1="6.75" x2="16" y1="16.75" y2="14.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:party-hat" {...props}></Icon>
