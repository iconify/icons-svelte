<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ycw0caczp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ycw0caczp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:circle-small" {...props}></Icon>
