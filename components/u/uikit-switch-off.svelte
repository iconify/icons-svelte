<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kkcg5tbey.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kkcg5tbey"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-switch-off" {...props}></Icon>
