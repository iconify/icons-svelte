<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/j4iqorxhr.css';
import '../../css/j/j70l0sbsx.css';
import '../../css/r/rpn_ihqbr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="j4iqorxhr"/><circle class="j70l0sbsx"/><circle class="rpn_ihqbr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:lava-lamp" {...props}></Icon>
