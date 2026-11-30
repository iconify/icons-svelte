<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yg7cvj0dn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yg7cvj0dn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:css-logo" {...props}></Icon>
