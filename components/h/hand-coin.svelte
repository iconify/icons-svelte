<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qzclm4bwj.css';
import '../../css/n/njmoq_b4w.css';
import '../../css/n/nvcjllbuw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="qzclm4bwj"/><line x1="3" x2="3" y1="12.5" y2="20.5"/><path class="njmoq_b4w"/><path class="nvcjllbuw"/><line x1="14.5" x2="14.5" y1="5" y2="8"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hand-coin" {...props}></Icon>
