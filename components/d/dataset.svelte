<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/uc_wtxmyc.css';
import '../../css/q/qx1wfik7a.css';
import '../../css/p/pl8f25-nx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uc_wtxmyc"/><path class="qx1wfik7a"/><path class="pl8f25-nx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:dataset" {...props}></Icon>
