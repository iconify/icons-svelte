<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z_fl7p6df.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z_fl7p6df"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:clion-logo-filled" {...props}></Icon>
