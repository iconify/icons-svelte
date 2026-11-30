<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bmk6fzbaa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bmk6fzbaa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:stackshare-logo" {...props}></Icon>
