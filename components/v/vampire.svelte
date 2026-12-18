<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lz_4x6biv.css';
import '../../css/n/ngh2l6b_n.css';
import '../../css/k/kji2bhbmy.css';
import '../../css/r/rqnq57ujo.css';
import '../../css/d/dqy_jiu1u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="lz_4x6biv"/><path class="ngh2l6b_n"/><circle class="kji2bhbmy"/><circle class="rqnq57ujo"/><path class="dqy_jiu1u"/><line x1="10.5" x2="10.75" y1="15.72" y2="17.5"/><line x1="13.5" x2="13.25" y1="15.72" y2="17.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:vampire" {...props}></Icon>
