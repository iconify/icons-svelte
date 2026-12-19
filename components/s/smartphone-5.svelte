<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f6aiezb1o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f6aiezb1o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:smartphone-5" {...props}></Icon>
