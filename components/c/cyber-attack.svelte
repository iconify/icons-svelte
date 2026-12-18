<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i1pwzibhb.css';
import '../../css/x/xjxqslyzy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i1pwzibhb"/><line x1="21.25" x2="11" y1="2.75" y2="13"/><path class="xjxqslyzy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cyber-attack" {...props}></Icon>
