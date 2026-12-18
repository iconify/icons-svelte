<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/asmvu3amk.css';
import '../../css/h/h50ki8bra.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="asmvu3amk"/><path class="h50ki8bra"/><line x1="3.5" x2="9" y1="15.5" y2="15.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:motorcycle-helmet" {...props}></Icon>
