<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j71bxd_qu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j71bxd_qu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-dots-circle" {...props}></Icon>
