<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i-6k4nbns.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i-6k4nbns"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:poker-heart" {...props}></Icon>
