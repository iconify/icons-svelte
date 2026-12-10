<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ii7po2j7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ii7po2j7u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:folder-arrow-down-fill" {...props}></Icon>
