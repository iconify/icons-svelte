<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/onj3pfmqf.css';
import '../../css/u/uwcbui_hk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="onj3pfmqf"/><line x1="17" x2="17" y1="4" y2="19.5"/><path class="uwcbui_hk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:text-vertical" {...props}></Icon>
