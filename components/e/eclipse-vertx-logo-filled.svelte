<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ucqtc1zic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ucqtc1zic"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:eclipse-vertx-logo-filled" {...props}></Icon>
