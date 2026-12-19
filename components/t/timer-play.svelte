<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f3llew3-z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f3llew3-z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:timer-play" {...props}></Icon>
