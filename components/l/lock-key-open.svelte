<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/ry6xbtbqr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ry6xbtbqr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:lock-key-open" {...props}></Icon>
