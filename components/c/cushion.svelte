<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/efpy6dbzr.css';
import '../../css/k/k5cuun4bu.css';
import '../../css/h/h2xa0p5oa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="efpy6dbzr"/><circle class="k5cuun4bu"/><path class="h2xa0p5oa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cushion" {...props}></Icon>
