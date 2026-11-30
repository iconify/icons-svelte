<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dnzrprbvg.css';
import '../../css/q/qyxbndbbh.css';
import '../../css/k/ksfyq8b5n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dnzrprbvg"/><path class="qyxbndbbh"/><path class="ksfyq8b5n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mouse-pointer-filled" {...props}></Icon>
