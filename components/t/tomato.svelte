<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fug8rmprs.css';
import '../../css/c/cp7h2cdhg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fug8rmprs"/><path class="cp7h2cdhg"/><line x1="12" x2="12.75" y1="5.08" y2="2.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tomato" {...props}></Icon>
