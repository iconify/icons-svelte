<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/x3wyelc1h.css';
import '../../css/n/nnv5q4bte.css';
import '../../css/c/c9gv-pvqs.css';
import '../../css/g/g4tnmub-p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x3wyelc1h"/><circle class="nnv5q4bte"/><circle class="c9gv-pvqs"/><circle class="g4tnmub-p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ternary" {...props}></Icon>
