<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zkp7549zq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zkp7549zq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-split-left" {...props}></Icon>
