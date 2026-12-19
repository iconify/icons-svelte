<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q2tbuqbjk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q2tbuqbjk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-octagon-bold" {...props}></Icon>
