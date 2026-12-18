<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qtwb_1l_b.css';
import '../../css/q/qwu_fxl2y.css';
import '../../css/y/y191ulxea.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qtwb_1l_b"/><line x1="7" x2="14" y1="7.5" y2="7.5"/><line x1="7" x2="10.5" y1="11" y2="11"/><circle class="qwu_fxl2y"/><path class="y191ulxea"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:reminder" {...props}></Icon>
