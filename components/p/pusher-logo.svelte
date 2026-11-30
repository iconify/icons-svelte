<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ald1enb3y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ald1enb3y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pusher-logo" {...props}></Icon>
