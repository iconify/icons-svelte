<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kutcesb0u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kutcesb0u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-arrow-up-left" {...props}></Icon>
