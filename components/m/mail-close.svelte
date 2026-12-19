<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nw1dyhk8k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nw1dyhk8k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mail-close" {...props}></Icon>
