<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ehojdkbuv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ehojdkbuv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:globe-clock" {...props}></Icon>
