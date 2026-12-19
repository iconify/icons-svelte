<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yovzt4zkt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yovzt4zkt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-align-vert-cl" {...props}></Icon>
