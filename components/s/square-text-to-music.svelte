<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wmjci0s9p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wmjci0s9p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-text-to-music" {...props}></Icon>
