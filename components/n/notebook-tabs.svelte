<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zy06embgn.css';
import '../../css/d/doxyqcb8h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="zy06embgn"/><line x1="7.5" x2="7.5" y1="3" y2="21"/><path class="doxyqcb8h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:notebook-tabs" {...props}></Icon>
