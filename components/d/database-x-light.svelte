<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/utjculbfp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="utjculbfp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:database-x-light" {...props}></Icon>
