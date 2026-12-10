<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f2d4fwn8q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="f2d4fwn8q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:database-x-fill" {...props}></Icon>
