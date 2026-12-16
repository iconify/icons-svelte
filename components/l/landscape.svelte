<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tlb574o9a.css';
import '../../css/s/shcfgnrru.css';
import '../../css/q/qpkwciblh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tlb574o9a"/><path class="shcfgnrru"/><path class="qpkwciblh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:landscape" {...props}></Icon>
