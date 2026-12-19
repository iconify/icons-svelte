<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vqo0cp1yt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vqo0cp1yt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-right-bracket-lower-corner" {...props}></Icon>
