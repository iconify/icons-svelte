<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xnkwhrbxc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xnkwhrbxc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-left-bar-3" {...props}></Icon>
