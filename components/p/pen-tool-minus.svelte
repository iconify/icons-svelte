<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sg7e_8rld.css';
import '../../css/c/c5qsdcctg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sg7e_8rld"/><line x1="12" x2="12" y1="3.5" y2="10.25"/><path class="c5qsdcctg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pen-tool-minus" {...props}></Icon>
