<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/epk5f1bqk.css';
import '../../css/q/qiwfqpb4u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="epk5f1bqk"/><line x1="12" x2="12" y1="4.5" y2="2.75"/><path class="qiwfqpb4u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pine-cone" {...props}></Icon>
