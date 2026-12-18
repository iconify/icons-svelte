<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qcs_7qqsg.css';
import '../../css/s/s_6suum4s.css';
import '../../css/p/pk2ho4bik.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="qcs_7qqsg"/><rect class="s_6suum4s"/><path class="pk2ho4bik"/><line x1="10" x2="14" y1="18.25" y2="18.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:astronaut" {...props}></Icon>
