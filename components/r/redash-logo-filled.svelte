<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yoais8b5q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yoais8b5q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:redash-logo-filled" {...props}></Icon>
