<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/htlzocbge.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="htlzocbge"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:plausible-analytics-logo-filled" {...props}></Icon>
