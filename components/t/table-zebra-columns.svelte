<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s912b7q8z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s912b7q8z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-zebra-columns" {...props}></Icon>
