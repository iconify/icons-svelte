<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zud-6tbmq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zud-6tbmq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-circle-vert-line" {...props}></Icon>
