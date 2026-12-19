<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tma5yombn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tma5yombn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:home-line-vert" {...props}></Icon>
