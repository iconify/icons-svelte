<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zdgim0qyg.css';
import '../../css/r/rupuk6bxu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="zdgim0qyg"/><line x1="7" x2="17" y1="5.75" y2="5.75"/><path class="rupuk6bxu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:razor" {...props}></Icon>
