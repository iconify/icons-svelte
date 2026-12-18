<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xz_xowb0g.css';
import '../../css/u/umjh-nbuk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="18" y1="20.5" y2="3.5"/><circle class="xz_xowb0g"/><path class="umjh-nbuk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:fishing-rod" {...props}></Icon>
