<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o583htbnd.css';
import '../../css/z/zr8ze3fet.css';
import '../../css/x/x1455jvuw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o583htbnd"/><line x1="12" x2="12" y1="18.5" y2="21.25"/><path class="zr8ze3fet"/><path class="x1455jvuw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:radish" {...props}></Icon>
