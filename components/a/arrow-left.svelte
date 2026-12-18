<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w-7l_pb-q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w-7l_pb-q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:arrow-left" {...props}></Icon>
