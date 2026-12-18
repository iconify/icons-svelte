<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/eh7x5yb4x.css';
import '../../css/z/z62j22boa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="eh7x5yb4x"/><path class="z62j22boa"/><line x1="12" x2="12" y1="17" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:heart-hands" {...props}></Icon>
