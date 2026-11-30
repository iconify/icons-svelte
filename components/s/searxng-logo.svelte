<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y-jt6ebmt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y-jt6ebmt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:searxng-logo" {...props}></Icon>
