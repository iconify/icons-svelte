<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zhkwuv_cs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zhkwuv_cs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-right-bar-3" {...props}></Icon>
