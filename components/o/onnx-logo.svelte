<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p0fghfbhm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p0fghfbhm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:onnx-logo" {...props}></Icon>
