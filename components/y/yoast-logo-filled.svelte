<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nh0zw-btf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nh0zw-btf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:yoast-logo-filled" {...props}></Icon>
