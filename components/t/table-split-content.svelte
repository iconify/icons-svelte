<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hgtmzibfi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hgtmzibfi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-split-content" {...props}></Icon>
