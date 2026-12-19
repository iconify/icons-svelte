<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xi12kxydb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xi12kxydb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-scan" {...props}></Icon>
