<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zc14tq5yx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zc14tq5yx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ticket-discount-bold" {...props}></Icon>
