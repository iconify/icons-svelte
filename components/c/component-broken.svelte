<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lmlb8-bmo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lmlb8-bmo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:component-broken" {...props}></Icon>
