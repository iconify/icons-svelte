<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x1hvtxbfe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x1hvtxbfe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-smile-ai" {...props}></Icon>
