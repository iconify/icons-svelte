<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r22dll1oz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r22dll1oz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:book-exclamation-point" {...props}></Icon>
