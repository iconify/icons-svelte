<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fd66qobcx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fd66qobcx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hive-logo" {...props}></Icon>
