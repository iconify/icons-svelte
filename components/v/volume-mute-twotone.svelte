<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hantvhxbu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hantvhxbu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:volume-mute-twotone" {...props}></Icon>
