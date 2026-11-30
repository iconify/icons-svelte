<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f-zvi5b0q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f-zvi5b0q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ktor-logo" {...props}></Icon>
