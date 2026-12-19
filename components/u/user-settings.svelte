<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kf3e4cqjg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kf3e4cqjg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-settings" {...props}></Icon>
