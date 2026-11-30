<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p7936sd3b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p7936sd3b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-echarts-logo-filled" {...props}></Icon>
