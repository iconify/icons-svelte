<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h93h9cblx.css';
import '../../css/r/r8-glbbsi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h93h9cblx"/><path class="r8-glbbsi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:eraser-line-duo-stroke" {...props}></Icon>
