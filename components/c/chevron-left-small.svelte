<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dd7no8bwu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dd7no8bwu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:chevron-left-small" {...props}></Icon>
