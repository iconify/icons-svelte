<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s4r7ksbjb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s4r7ksbjb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:qt-logo-filled" {...props}></Icon>
