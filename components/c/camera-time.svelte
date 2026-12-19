<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/awqo4viqj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="awqo4viqj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:camera-time" {...props}></Icon>
