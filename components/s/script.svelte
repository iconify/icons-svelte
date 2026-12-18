<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u9r90r4hz.css';
import '../../css/e/e50dicd-b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u9r90r4hz"/><path class="e50dicd-b"/><line x1="11" x2="16" y1="8" y2="8"/><line x1="11" x2="14" y1="11.5" y2="11.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:script" {...props}></Icon>
