<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y86wox_7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y86wox_7u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:koyeb-logo-filled" {...props}></Icon>
