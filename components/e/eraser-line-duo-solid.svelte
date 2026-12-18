<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qh9saab-r.css';
import '../../css/b/bfzk8ih3q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qh9saab-r"/><path class="bfzk8ih3q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:eraser-line-duo-solid" {...props}></Icon>
