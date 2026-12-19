<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qblj-89nu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qblj-89nu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-video-ai" {...props}></Icon>
