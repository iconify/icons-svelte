<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kstvc6buj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kstvc6buj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-video-ai" {...props}></Icon>
