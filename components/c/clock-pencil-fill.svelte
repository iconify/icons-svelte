<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j-xwoo3cn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="j-xwoo3cn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clock-pencil-fill" {...props}></Icon>
