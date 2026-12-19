<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b1fug4dhn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b1fug4dhn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-right-bar-5" {...props}></Icon>
