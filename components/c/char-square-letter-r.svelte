<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vi6p3db7j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vi6p3db7j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-r" {...props}></Icon>
