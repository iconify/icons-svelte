<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/agxv6ubut.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="agxv6ubut"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:ubuntu-solid" {...props}></Icon>
