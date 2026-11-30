<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rbj9ncc5b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rbj9ncc5b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cline-logo" {...props}></Icon>
