<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s8q2a6bcz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="s8q2a6bcz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:alarm-slash-bold" {...props}></Icon>
