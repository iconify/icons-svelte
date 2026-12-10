<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g9719cqxs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="g9719cqxs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:alarm-slash" {...props}></Icon>
