<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ii8nppb4o.css';
import '../../css/j/j_ww7_b1e.css';
import '../../css/g/gtc4iceqv.css';
import '../../css/x/xltdvabpj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ii8nppb4o"/><circle class="j_ww7_b1e"/><circle class="gtc4iceqv"/><path class="xltdvabpj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cat" {...props}></Icon>
