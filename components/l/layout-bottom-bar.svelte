<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yuzpwwb5t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yuzpwwb5t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-bottom-bar" {...props}></Icon>
