<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zqzuk1bqe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="zqzuk1bqe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:globe-simple-clock-bold" {...props}></Icon>
