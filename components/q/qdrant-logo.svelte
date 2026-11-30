<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ayehw8_jp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ayehw8_jp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:qdrant-logo" {...props}></Icon>
