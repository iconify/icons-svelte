<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h4o_xcave.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h4o_xcave"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-user-s" {...props}></Icon>
