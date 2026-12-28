<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yb2p259nn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yb2p259nn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:plug" {...props}></Icon>
