<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tvtx2iehh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tvtx2iehh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mic-ai" {...props}></Icon>
