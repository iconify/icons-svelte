<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/a615a3bzn.css';
import '../../css/q/q4l26ubom.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a615a3bzn"/><line x1="12" x2="12" y1="13" y2="9.5"/><path class="q4l26ubom"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:investment-plus" {...props}></Icon>
