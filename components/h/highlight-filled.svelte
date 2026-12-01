<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f09-h-bcj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f09-h-bcj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:highlight-filled" {...props}></Icon>
