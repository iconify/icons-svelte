<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zmbpf8jeo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zmbpf8jeo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-image-dashed" {...props}></Icon>
