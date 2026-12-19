<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s94apibjg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s94apibjg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-smile-ai" {...props}></Icon>
