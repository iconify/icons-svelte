<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nsxbv3bbi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nsxbv3bbi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-image-big-arrow-down" {...props}></Icon>
