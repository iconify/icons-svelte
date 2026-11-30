<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rob046bnx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rob046bnx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:jira-logo-filled" {...props}></Icon>
