<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/q8_aj-28n.css';
import '../../css/m/m39sc3exa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="q8_aj-28n"/><line x1="4.5" x2="9.5" y1="13" y2="13"/><rect class="m39sc3exa"/><line x1="13" x2="19.5" y1="9.67" y2="9.67"/><line x1="13" x2="19.5" y1="14.33" y2="14.33"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:litmus-paper" {...props}></Icon>
