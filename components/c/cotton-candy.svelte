<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vssq2fg7v.css';
import '../../css/x/xiuoxwufk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vssq2fg7v"/><line x1="12" x2="12" y1="16" y2="21.25"/><path class="xiuoxwufk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cotton-candy" {...props}></Icon>
