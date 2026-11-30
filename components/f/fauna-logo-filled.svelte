<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b-r415xnd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b-r415xnd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fauna-logo-filled" {...props}></Icon>
