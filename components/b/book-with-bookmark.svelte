<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr-9w8aup.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="zr-9w8aup"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:book-with-bookmark" {...props}></Icon>
