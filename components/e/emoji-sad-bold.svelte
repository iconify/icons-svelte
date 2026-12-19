<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/afzsvk99n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="afzsvk99n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:emoji-sad-bold" {...props}></Icon>
