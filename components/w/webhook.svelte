<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/aoe6evbes.css';
import '../../css/p/p6it_drah.css';
import '../../css/t/tvj9lpkdj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="aoe6evbes"/><path class="p6it_drah"/><path class="tvj9lpkdj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:webhook" {...props}></Icon>
