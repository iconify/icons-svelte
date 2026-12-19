<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sf-b46b6e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sf-b46b6e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shopping-bag-ai" {...props}></Icon>
