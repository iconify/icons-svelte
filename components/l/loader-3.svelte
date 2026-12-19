<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eypmyt_ly.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eypmyt_ly"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:loader-3" {...props}></Icon>
