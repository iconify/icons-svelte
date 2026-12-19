<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kf87sgb0s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kf87sgb0s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:emoji-big-mouth" {...props}></Icon>
