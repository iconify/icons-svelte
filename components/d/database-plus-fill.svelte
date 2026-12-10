<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a9ybpljpo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="a9ybpljpo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:database-plus-fill" {...props}></Icon>
