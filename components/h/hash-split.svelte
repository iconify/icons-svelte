<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yftl1rbwn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yftl1rbwn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hash-split" {...props}></Icon>
