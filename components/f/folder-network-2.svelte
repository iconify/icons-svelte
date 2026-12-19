<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yxuqxoroq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yxuqxoroq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-network-2" {...props}></Icon>
