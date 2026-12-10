<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gzth61b5y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="gzth61b5y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:heart-slash-fill" {...props}></Icon>
