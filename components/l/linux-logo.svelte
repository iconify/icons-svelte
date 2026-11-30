<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zo8ksgwsn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zo8ksgwsn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:linux-logo" {...props}></Icon>
