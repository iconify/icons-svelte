<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/deizracqj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="deizracqj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:couchbase-logo-filled" {...props}></Icon>
