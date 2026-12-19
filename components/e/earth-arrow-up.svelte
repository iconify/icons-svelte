<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s0gqxxbbv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s0gqxxbbv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-arrow-up" {...props}></Icon>
