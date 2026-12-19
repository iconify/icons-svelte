<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/leh3q6vtt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="leh3q6vtt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-check-l" {...props}></Icon>
