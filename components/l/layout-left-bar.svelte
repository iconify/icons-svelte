<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b49xhjm1p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b49xhjm1p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-left-bar" {...props}></Icon>
