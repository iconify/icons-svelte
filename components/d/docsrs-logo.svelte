<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wt379xbdt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wt379xbdt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:docsrs-logo" {...props}></Icon>
