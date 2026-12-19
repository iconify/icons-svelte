<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/anqu0dbne.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="anqu0dbne"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:send-up-left" {...props}></Icon>
