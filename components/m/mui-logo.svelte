<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ax2sx9iao.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ax2sx9iao"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mui-logo" {...props}></Icon>
