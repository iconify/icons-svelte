<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ivv6dac4v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ivv6dac4v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:expand-simple" {...props}></Icon>
