<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mpms0nf0o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mpms0nf0o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:usb" {...props}></Icon>
