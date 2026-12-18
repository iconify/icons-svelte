<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/re0ayr6yj.css';
import '../../css/k/k8my1uyzk.css';
import '../../css/j/j0a7pdblt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="re0ayr6yj"/><path class="k8my1uyzk"/><path class="j0a7pdblt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:directions" {...props}></Icon>
