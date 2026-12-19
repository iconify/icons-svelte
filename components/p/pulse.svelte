<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e10nl7bis.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e10nl7bis"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:pulse" {...props}></Icon>
