<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x-y2__hwq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x-y2__hwq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pagerduty-logo" {...props}></Icon>
