<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kc8u4bctu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kc8u4bctu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-macos-simple" {...props}></Icon>
