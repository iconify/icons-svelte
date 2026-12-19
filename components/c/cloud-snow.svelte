<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g9s81tbtj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g9s81tbtj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-snow" {...props}></Icon>
