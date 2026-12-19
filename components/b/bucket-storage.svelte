<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yfj9p5bxl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yfj9p5bxl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bucket-storage" {...props}></Icon>
