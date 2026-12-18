<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/s_eyj5c3w.css';
import '../../css/c/cu1zqobyh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s_eyj5c3w"/><path class="cu1zqobyh"/><line x1="2.75" x2="21.25" y1="19.5" y2="19.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:rock" {...props}></Icon>
