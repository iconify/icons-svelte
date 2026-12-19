<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a80201b1m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a80201b1m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:image-segmentation" {...props}></Icon>
