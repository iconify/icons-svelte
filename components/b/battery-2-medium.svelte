<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lga0aebhu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lga0aebhu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-2-medium" {...props}></Icon>
