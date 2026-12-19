<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s5q_fbcza.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s5q_fbcza"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tag-text" {...props}></Icon>
