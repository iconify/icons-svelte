<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nh_dwb0de.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nh_dwb0de"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:clipboard-user" {...props}></Icon>
