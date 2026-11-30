<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rv5nrvbyi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rv5nrvbyi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:jira-logo" {...props}></Icon>
