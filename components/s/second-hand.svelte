<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mzavb3ozt.css';
import '../../css/u/untf9pflr.css';
import '../../css/d/d4pgmbcwt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mzavb3ozt"/><circle class="untf9pflr"/><path class="d4pgmbcwt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:second-hand" {...props}></Icon>
