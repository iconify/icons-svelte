<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yq6lzrbhu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yq6lzrbhu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:user-round-shield" {...props}></Icon>
