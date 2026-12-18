<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/natcxcbwg.css';
import '../../css/r/rdq9h-uxl.css';
import '../../css/c/cglo-d4pv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="natcxcbwg"/><path class="rdq9h-uxl"/><path class="cglo-d4pv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:paintbrush" {...props}></Icon>
