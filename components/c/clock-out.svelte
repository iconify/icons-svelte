<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/ql1spvjlx.css';
import '../../css/i/iodf7b1vu.css';
import '../../css/l/lm0a997kn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ql1spvjlx"/><path class="iodf7b1vu"/><line x1="15" x2="21.25" y1="12" y2="12"/><path class="lm0a997kn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:clock-out" {...props}></Icon>
