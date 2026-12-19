<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a63hbibvy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a63hbibvy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tag-vert-text" {...props}></Icon>
