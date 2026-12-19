<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k6u9ssdvs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k6u9ssdvs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:moon-star" {...props}></Icon>
