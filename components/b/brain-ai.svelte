<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nul-4f5en.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nul-4f5en"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brain-ai" {...props}></Icon>
