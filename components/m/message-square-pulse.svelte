<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mvl9wqbxg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mvl9wqbxg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-pulse" {...props}></Icon>
