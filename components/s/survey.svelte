<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bz6jd_2qk.css';
import '../../css/q/qe8fp320q.css';
import '../../css/x/xkdn2ac7s.css';
import '../../css/c/cgbnkemkj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bz6jd_2qk"/><rect class="qe8fp320q"/><circle class="xkdn2ac7s"/><line x1="12" x2="16" y1="11" y2="11"/><circle class="cgbnkemkj"/><line x1="12" x2="16" y1="16" y2="16"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:survey" {...props}></Icon>
