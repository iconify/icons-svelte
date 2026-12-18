<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lcgkaac9w.css';
import '../../css/k/kv915tb6j.css';
import '../../css/t/t4mn2jbsa.css';
import '../../css/r/rqdbhfbgo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lcgkaac9w"/><line x1="12" x2="12" y1="9" y2="11.5"/><path class="kv915tb6j"/><circle class="t4mn2jbsa"/><circle class="rqdbhfbgo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:decision-tree" {...props}></Icon>
