<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dy6dolf_i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dy6dolf_i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:volume-mute-broken" {...props}></Icon>
